# Suburb Quilt Map

An interactive map that shades every Victorian suburb a different colour, like a
patchwork quilt. Hover a suburb to highlight it and see its name, search with
autocomplete, adjust fill opacity, and toggle the street map underneath.

**Live map:** https://ludichris000.github.io/suburb-quilt/

Built with [Leaflet](https://leafletjs.com/) using suburb boundaries from the
Australian Bureau of Statistics (ABS) Suburbs and Localities (SAL) dataset.

---

## Files

| File | What it is |
|------|------------|
| `index.html` | The map page (served automatically by GitHub Pages). |
| `victoria-suburbs.geojson` | Victoria suburb data (loaded by default). |
| `nsw-suburbs.geojson` | New South Wales suburb data. |
| `qld-suburbs.geojson` | Queensland suburb data. |
| `sa-suburbs.geojson` | South Australia suburb data. |
| `wa-suburbs.geojson` | Western Australia suburb data. |
| `tas-suburbs.geojson` | Tasmania suburb data. |
| `nt-suburbs.geojson` | Northern Territory suburb data. |
| `act-suburbs.geojson` | Australian Capital Territory suburb data. |
| `victoria-councils.geojson` ... `act-councils.geojson` | Council (LGA) boundary lines for each state, used by the "Council borders" toggle. |

All files must sit in the same folder of the repo. Upload every state file you
want available in the dropdown; the map only downloads one at a time, when that
state is chosen, so having all eight in the repo costs nothing at view time.

---

## Publishing on GitHub Pages

These files are made to be hosted on GitHub Pages, which serves them over real
HTTP so the map's data file loads correctly (no local server needed).

1. Upload `index.html` and `victoria-suburbs.geojson` to the repo
   (drag-and-drop via **Add file > Upload files**, or push with Git).
2. In the repo, go to **Settings > Pages**.
3. Under **Source**, choose **Deploy from a branch**, branch **main**, folder
   **/ (root)**, and **Save**.
4. Wait a minute, then open the published URL:
   `https://ludichris000.github.io/suburb-quilt/`

Because the page is named `index.html`, the bare folder URL works; you do not need
to add a filename.

To update the map later, just upload a new version of either file and Pages
republishes automatically within a minute or two.

---

## Running it locally (optional)

If you want to test changes before pushing, you still need a local server, because
browsers block a page from reading the `.geojson` directly off disk.

```
python -m http.server
```

then open `http://localhost:8000/`.

---

## Using the map

- **State dropdown** (top-left): switch between states and territories. The chosen
  state's suburbs download on selection (larger states take a moment the first
  time), and the map recentres on that state.
- **Hover** a suburb to highlight it; its name shows top-centre.
- **Search box** (top-left): start typing and matching suburbs appear in a
  dropdown. Arrow keys + Enter, or click a suggestion, to zoom to it.
- **Fill opacity slider** (bottom-left): fade the suburb colours up or down to see
  more or less of the street map beneath.
- **Colour: by suburb / by council** (bottom-left button): switch between giving
  every suburb its own colour, or colouring all suburbs in a council the same so
  each council reads as one patch. Each suburb is assigned to the council it
  overlaps most (largest-overlap spatial join against the ABS LGA 2025 boundaries).
- **Council borders: on / off** (bottom-left button): overlay the council (LGA)
  boundary lines on top of the suburb quilt.
- The hover readout shows the suburb and its council, e.g. "Elwood — Port Phillip".
- **Hide/Show street map** (top-right): toggle the background map.
- **Suburb name labels** appear at the centre of each shape once you zoom in
  (zoom level 12+). Change `LABEL_MIN_ZOOM` in `index.html` to adjust.
- **Click** a suburb to zoom to its boundary.

---

## Making it work for another state

The ABS boundary data covers all of Australia, so any state or territory can be
built the same way. You need the ABS SAL shapefile and a way to convert it.

### What you need

The ABS SAL shapefile set, four files that must stay together:

- `SAL_2021_AUST_GDA2020.shp` (the shapes)
- `SAL_2021_AUST_GDA2020.dbf` (the names, this one is essential)
- `SAL_2021_AUST_GDA2020.shx`
- `SAL_2021_AUST_GDA2020.prj`

Download from the ABS "Digital boundary files" page: search for
**ASGS Edition 3 Suburbs and Localities (SAL) Shapefile GDA2020**, starting at
<https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs>

Relevant fields inside the data:

- `SAL_NAME21` - the suburb / locality name
- `STE_NAME21` - the state name, one of:
  `New South Wales`, `Victoria`, `Queensland`, `South Australia`,
  `Western Australia`, `Tasmania`, `Northern Territory`,
  `Australian Capital Territory`

### Option A - no coding, using mapshaper.org (recommended)

1. Go to <https://mapshaper.org>.
2. Drag in all four shapefile files together.
3. Open the **Console** and run (example for Queensland):
   ```
   -filter 'STE_NAME21 === "Queensland"'
   -simplify 8% keep-shapes
   ```
   Lower the percentage for a smaller/coarser file, raise it for crisper edges.
4. **Export** as **GeoJSON**.
5. Name it (e.g. `queensland-suburbs.geojson`) and update `DATA_URL` in the HTML
   (see below).

### Option B - Python script

With Python plus `pyshp` and `shapely` (`pip install pyshp shapely`), change the
`STATE` line and run:

```python
import shapefile, json, re
from shapely.geometry import shape, mapping
from shapely.ops import transform

STATE = "Queensland"          # change to any STE_NAME21 value
SHP   = "SAL_2021_AUST_GDA2020.shp"
OUT   = "queensland-suburbs.geojson"
TOL   = 0.0003                # simplification: smaller = crisper, larger = smaller file

r = shapefile.Reader(SHP)
flds = [f[0] for f in r.fields[1:]]
ni, si = flds.index("SAL_NAME21"), flds.index("STE_NAME21")

def clean(n):                 # strip ABS suffixes like "(Vic.)"
    return re.sub(r"\s*\([^)]*\)$", "", n).strip()

feats = []
for i in range(len(r)):
    rec = r.record(i)
    if rec[si] != STATE:
        continue
    shp = r.shape(i)
    if not shp.points:
        continue
    g = shape(shp.__geo_interface__).simplify(TOL, preserve_topology=True)
    if g.is_empty:
        continue
    g = transform(lambda x, y, z=None: (round(x, 5), round(y, 5)), g)
    feats.append({"type": "Feature",
                  "properties": {"SAL_NAME21": clean(rec[ni])},
                  "geometry": mapping(g)})

json.dump({"type": "FeatureCollection", "features": feats},
          open(OUT, "w"), separators=(",", ":"))
print(f"{len(feats)} suburbs written to {OUT}")
```

### Pointing the map at a different file

Open `index.html` and find this line near the top of the `<script>` section:

```javascript
const DATA_URL = "victoria-suburbs.geojson";
```

Change it to your new file name:

```javascript
const DATA_URL = "queensland-suburbs.geojson";
```

Upload both the new GeoJSON and the edited `index.html`, and Pages republishes.

### Notes

- **File size:** GitHub allows files up to 100 MB, but visitors download the whole
  GeoJSON on first load, so smaller is friendlier. This Victorian file is about
  5 MB at roughly 30 m simplification. Raise `TOL` (Option B) or lower the percent
  (Option A) for a lighter file.
- **Metro-only versions:** to limit to one city, filter by a longitude/latitude
  bounding box instead of, or in addition to, the state.
- **Split towns:** the ABS divides larger towns into districts, so "Ballarat"
  appears as Ballarat Central / East / North rather than one shape. That is the
  source data, not a bug.

---

## Data source and licence

Suburb boundaries: Australian Bureau of Statistics, Australian Statistical
Geography Standard (ASGS) Edition 3, Suburbs and Localities (SAL) 2021, GDA2020.

Council boundaries: Australian Bureau of Statistics, Local Government Areas (LGA)
2025, GDA2020.

ABS data is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

Base map tiles: (c) OpenStreetMap contributors, (c) CARTO.
