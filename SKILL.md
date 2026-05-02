---
name: interactive-heatmap
description: >
  Creates interactive HTML heatmap/choropleth maps from spreadsheet data using Folium.
  Use when the user wants to visualize geographic data as a heatmap, choropleth, or
  interactive map from Excel/CSV files. Triggers on "mapa", "heatmap", "mapa de calor",
  "choropleth", "interactive map", "geographic visualization", "map from spreadsheet",
  "visualize locations", "plot data on map". Handles Argentine geographic data
  (provincias, departamentos, localidades) with proper GADM boundaries, but works
  with any country/region.
---

# Interactive Heatmap Skill

Generates interactive HTML maps from spreadsheet data with choropleth fills, heat layers, and location labels.

## Workflow

### 1. Analyze Input Data

Read the user's Excel/CSV file. Identify:
- **Location column**: localidad, ciudad, city, location, etc.
- **Value column**: count, quantity, solicitudes, requests, etc.
- **Grouping column** (optional): departamento, partido, province, etc.

Ask the user which column to use for geographic lookup and which for the heat value.

### 2. Geocode Locations

For each unique location:

```python
from geopy.geocoders import Nominatim
geolocator = Nominatim(user_agent="heatmap_skill")

location = geolocator.geocode(f"{localidad_name}, {province}, {country}")
coords[localidad_name] = {"lat": location.latitude, "lon": location.longitude}
```

Save geocoded results to `localidades_coords.json` to avoid re-geocoding.

**For Argentine data**, use the georef API for departamento aggregation:
```python
import requests
url = f"https://apis.datos.gob.ar/georef/api/ubicacion?lat={lat}&lon={lon}&formato=json"
dept = requests.get(url).json()['ubicacion']['departamento']['nombre']
```

### 3. Aggregate by Region

Group data by departamento/partido for the choropleth layer:
```python
dept_counts = {}
for loc in coords:
    dept = get_departamento(loc['lat'], loc['lon'])
    dept_counts[dept] = dept_counts.get(dept, 0) + loc['count']
```

### 4. Get Boundary Polygons

**For Argentine data**, use GADM Level 2 (partidos):
- Download from GADM or use existing `partidos_bsas_gadm.geojson`
- Match departamento names to GADM `NAME_2` field using `remove_spaces()` normalization

**For other countries**, use appropriate GADM level or natural earth data.

### 5. Generate the Map

Use the template script below. Key components:

1. **Province/Region outline** — light background polygon, filter out Point geometries
2. **Choropleth layer** — colored partidos by count, inactive ones transparent
3. **Union boundary** — thick outer border of active partidos
4. **HeatMap layer** — gradient circles at each data point
5. **Location labels** — DivIcon text markers (not pin markers) at each data point
6. **Legend** — HTML color scale at bottom-right
7. **Title card** — fixed position stats at top-left
8. **Layer controls** — toggle layers on/off
9. **CSS fix** — hide any stray pin markers: `img.leaflet-marker-icon { display: none !important; }`

### 6. Styling Guidelines

- Color palette: blues from `#DBEAFE` to `#1E40AF`
- Labels: 11px bold, white text-shadow for readability
- Map tiles: CartoDB positron (clean, light background)
- All labels in user's language (translate English values like AUDITED→Auditado)
- "Desconocido" only for null values in location column
- Horizontal bars for long labels to avoid truncation

## Template Script

Save as `heatmap_final.py` in the user's working directory:

```python
import json
import folium
from folium.plugins import HeatMap, Fullscreen
from branca.colormap import LinearColormap
import pandas as pd
import unicodedata
import re
from shapely.geometry import shape, mapping
from shapely.ops import unary_union

def normalize(s):
    return unicodedata.normalize('NFKD', s).encode('ascii', 'ignore').decode('ascii').lower().strip()

def remove_spaces(s):
    return re.sub(r'\s+', '', normalize(s))

# --- CONFIGURATION ---
EXCEL_FILE = 'data.xlsx'
LOCATION_COL = 'Localidad'
VALUE_COL = None  # None = count rows, or specify column name
GROUP_COL = None   # departamento/partido column (optional)
COUNTRY = 'Argentina'
PROVINCE = 'Buenos Aires'
PROVINCE_GEOJSON = 'provincia.geojson'
PARTIDOS_GEOJSON = 'partidos.geojson'

# --- LOAD DATA ---
df = pd.read_excel(EXCEL_FILE)
df[LOCATION_COL] = df[LOCATION_COL].fillna('Desconocido')

# Count or sum
if VALUE_COL:
    loc_counts = df[df[LOCATION_COL] != 'Desconocido'].groupby(LOCATION_COL)[VALUE_COL].sum()
else:
    loc_counts = df[df[LOCATION_COL] != 'Desconocido'][LOCATION_COL].value_counts()

# --- GEOCODE ---
coords_file = 'localidades_coords.json'
try:
    with open(coords_file, 'r', encoding='utf-8') as f:
        coords = json.load(f)
except FileNotFoundError:
    from geopy.geocoders import Nominatim
    geolocator = Nominatim(user_agent="heatmap_skill")
    coords = []
    for name in loc_counts.index:
        loc = geolocator.geocode(f"{name}, {PROVINCE}, {COUNTRY}")
        if loc:
            coords.append({"localidad": name, "lat": loc.latitude, "lon": loc.longitude, "count": int(loc_counts[name])})
            print(f"  {name}: {loc.latitude:.4f}, {loc.longitude:.4f}")
    with open(coords_file, 'w', encoding='utf-8') as f:
        json.dump(coords, f, ensure_ascii=False, indent=2)

# --- AGGREGATE BY DEPARTAMENTO ---
dept_file = 'departamento_counts.json'
try:
    with open(dept_file, 'r', encoding='utf-8') as f:
        dept_counts = json.load(f)
except FileNotFoundError:
    import requests
    dept_counts = {}
    for c in coords:
        url = f"https://apis.datos.gob.ar/georef/api/ubicacion?lat={c['lat']}&lon={c['lon']}&formato=json"
        resp = requests.get(url, timeout=10)
        dept = resp.json().get('ubicacion', {}).get('departamento', {}).get('nombre')
        if dept:
            dept_counts[dept] = dept_counts.get(dept, 0) + c['count']
    with open(dept_file, 'w', encoding='utf-8') as f:
        json.dump(dept_counts, f, ensure_ascii=False, indent=2)

# --- LOAD GADM POLYGONS ---
with open(PARTIDOS_GEOJSON, 'r', encoding='utf-8') as f:
    gadm_geo = json.load(f)

with open(PROVINCE_GEOJSON, 'r', encoding='utf-8') as f:
    prov_geo = json.load(f)

# --- MATCH NAMES ---
gadm_names = [f['properties']['NAME_2'] for f in gadm_geo['features']]
gadm_lookup = {remove_spaces(n): n for n in gadm_names}

dept_counts_matched = {}
for dept, count in dept_counts.items():
    key = remove_spaces(dept)
    if key in gadm_lookup:
        dept_counts_matched[gadm_lookup[key]] = dept_counts_matched.get(gadm_lookup[key], 0) + count

active_names = set(dept_counts_matched.keys())
max_count = max(dept_counts_matched.values()) if dept_counts_matched else 1

# --- UNION BOUNDARY ---
active_polygons = [shape(f['geometry']) for f in gadm_geo['features'] if f['properties']['NAME_2'] in active_names]
union = unary_union(active_polygons)
if union.geom_type == 'MultiPolygon':
    boundaries = [poly.exterior for poly in union.geoms]
    union_exterior = unary_union(boundaries)
elif union.geom_type == 'Polygon':
    union_exterior = union.exterior
boundary_geojson = mapping(union_exterior)

# --- BUILD MAP ---
m = folium.Map(location=[-35.5, -60.5], zoom_start=7, tiles='CartoDB positron', control_scale=True)
Fullscreen().add_to(m)

# Province outline (filter out Points and CABA)
prov_filtered = {
    'type': 'FeatureCollection',
    'features': [f for f in prov_geo['features']
                 if f['properties'].get('id') != '02'
                 and f['geometry'].get('type') not in ('Point',)]
}
if prov_filtered['features']:
    folium.GeoJson(prov_filtered, name='Provincia',
        style_function=lambda f: {'fillColor': '#F8FAFC', 'color': '#CBD5E1', 'weight': 0.5, 'fillOpacity': 0.15}
    ).add_to(m)

# Choropleth
folium.GeoJson(gadm_geo, name='Partidos con actividad',
    style_function=lambda feature: {
        'fillColor': LinearColormap(
            colors=['#DBEAFE', '#93C5FD', '#60A5FA', '#3B82F6', '#1E40AF'],
            vmin=1, vmax=max_count
        )(dept_counts_matched.get(feature['properties']['NAME_2'], 0)),
        'color': '#94A3B8' if feature['properties']['NAME_2'] in active_names else 'transparent',
        'weight': 0.3 if feature['properties']['NAME_2'] in active_names else 0,
        'fillOpacity': 0.55 if feature['properties']['NAME_2'] in active_names else 0,
    },
    tooltip=folium.GeoJsonTooltip(fields=['NAME_2'], aliases=['Partido:'])
).add_to(m)

# Union boundary
folium.GeoJson(
    {'type': 'FeatureCollection', 'features': [{'type': 'Feature', 'properties': {}, 'geometry': boundary_geojson}]},
    name='Borde exterior',
    style_function=lambda f: {'color': '#1E40AF', 'weight': 4, 'opacity': 1, 'fillOpacity': 0}
).add_to(m)

# Heatmap
heat_data = [[c['lat'], c['lon'], c['count']] for c in coords]
HeatMap(heat_data, radius=28, blur=20, max_zoom=10, min_opacity=0.45,
    gradient={0.2: '#BFDBFE', 0.4: '#93C5FD', 0.6: '#60A5FA', 0.8: '#3B82F6', 1.0: '#1E40AF'}
).add_to(m)

# Labels
label_group = folium.FeatureGroup(name='Localidades', show=True)
for c in coords:
    label = f"{c['localidad'].title()} ({c['count']})"
    folium.Marker(
        location=[c['lat'], c['lon']],
        icon=folium.DivIcon(
            icon_size=(200, 24), icon_anchor=(100, 12),
            html=f'<div style="font-size:11px;font-weight:700;font-family:Segoe UI,system-ui,sans-serif;'
                 f'color:#1E293B;text-align:center;white-space:nowrap;'
                 f'text-shadow:1px 1px 2px white,-1px -1px 2px white,1px -1px 2px white,-1px 1px 2px white;'
                 f'pointer-events:none;">{label}</div>'
        )
    ).add_to(label_group)
label_group.add_to(m)

# Legend
total = sum(c['count'] for c in coords)
legend_html = f"""
<div style="position:fixed;bottom:30px;right:15px;z-index:9999;
 background:white;padding:10px 14px;border-radius:8px;
 box-shadow:0 2px 8px rgba(0,0,0,0.15);
 font-family:'Segoe UI',system-ui,sans-serif;">
  <p style="margin:0 0 4px 0;font-size:12px;font-weight:600;color:#1E293B;">Solicitudes por partido</p>
  <div style="display:flex;align-items:center;gap:2px;">
    <span style="background:#DBEAFE;display:inline-block;width:28px;height:14px;border-radius:2px;"></span>
    <span style="background:#93C5FD;display:inline-block;width:28px;height:14px;border-radius:2px;"></span>
    <span style="background:#60A5FA;display:inline-block;width:28px;height:14px;border-radius:2px;"></span>
    <span style="background:#3B82F6;display:inline-block;width:28px;height:14px;border-radius:2px;"></span>
    <span style="background:#1E40AF;display:inline-block;width:28px;height:14px;border-radius:2px;"></span>
  </div>
  <div style="display:flex;justify-content:space-between;font-size:10px;color:#64748B;margin-top:2px;">
    <span>1</span><span>{max_count}</span>
  </div>
</div>
"""
m.get_root().html.add_child(folium.Element(legend_html))

# Title
title_html = f"""
<div style="position:fixed;top:15px;left:60px;z-index:9999;
 background:white;padding:16px 24px;border-radius:12px;
 box-shadow:0 2px 12px rgba(0,0,0,0.1);
 font-family:'Segoe UI',system-ui,sans-serif;max-width:380px;border-left:4px solid #1E40AF;">
  <h2 style="margin:0;font-size:18px;font-weight:700;color:#1E40AF;">Mapa de Calor de Solicitudes</h2>
  <p style="margin:6px 0 0 0;font-size:13px;color:#64748B;line-height:1.4;">
    Corredor Sanitario — Provincia de Buenos Aires</p>
  <p style="margin:4px 0 0 0;font-size:12px;color:#94A3B8;">
    {total} solicitudes | {len(dept_counts_matched)} partidos con actividad</p>
</div>
"""
m.get_root().html.add_child(folium.Element(title_html))

folium.LayerControl().add_to(m)
m.save('mapa_calor_solicitudes.html')

# CSS fix: hide stray pin markers
with open('mapa_calor_solicitudes.html', 'r', encoding='utf-8') as f:
    html = f.read()
html = html.replace('</head>', '<style>img.leaflet-marker-icon { display: none !important; }</style>\n</head>')
with open('mapa_calor_solicitudes.html', 'w', encoding='utf-8') as f:
    f.write(html)

print(f'Saved: mapa_calor_solicitudes.html ({total} solicitudes, {len(dept_counts_matched)} partidos, {len(coords)} localidades)')
```

## Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Pin markers on map | GeoJsonTooltip creates img markers | CSS: `img.leaflet-marker-icon { display: none !important; }` |
| CABA polygon visible | provincia.geojson includes CABA | Filter `f['properties'].get('id') != '02'` |
| Stray marker near Olavarría | provincia.geojson has Point geometries (centroids) | Filter `f['geometry'].get('type') not in ('Point',)` |
| Labels hidden by CSS | CSS rule too broad | Use `img.leaflet-marker-icon` not `.leaflet-marker-icon` |
| Wrong localidad geocoded | Ambiguous names (e.g., ALBERTI → CABA) | Fix coords manually in localidades_coords.json |
| Departamento name mismatch | GADM uses different spelling | Use `remove_spaces()` normalization + MANUAL_MAP overrides |

## Customization

- **Colors**: Edit gradient values in HeatMap() and LinearColormap()
- **Zoom**: Change `zoom_start` in folium.Map()
- **Label size**: Edit `font-size` in DivIcon html
- **Heatmap radius**: Change `radius` and `blur` in HeatMap()
- **Boundary width**: Change `weight` in union boundary style
