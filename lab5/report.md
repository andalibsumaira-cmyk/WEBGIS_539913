# Web GIS Lab 5 – A spatial API: querying and collecting data with GeoDjango

**Name:** Sumaira Andalib  **Registration No:** 539913
**Repository:** https://github.com/andalibsumaira-cmyk/WEBGIS_539913 (folder `lab5`)

## 1. Checkpoint screenshots

All screenshots are uncropped, with the taskbar date and time, in the folder `lab05webgis/`, in the order they were taken.

| Checkpoint | Shows |
|---|---|
| 1 | `pip freeze` output and the district count (160) |
| 2 | District 1 (Bagh) in the browsable API; `/api/districts/?format=json` = 906 kB in the Network tab |
| 3 | The map with one `in_bbox` request and its size in the Network tab |
| 4 | `geometry(POINT,4326)` and its GiST index from `sqlmigrate`; the three facilities in the admin |
| 5 | The 201 Created answer and the three 400 error messages |
| 6 | The add form on the map, and the four Part 6 tests |
| 7 | A 25 km search around Islamabad finding 6 facilities (extension) |

## 2. Software and pip freeze

Python 3.14.2, PostgreSQL 17.11 with PostGIS 3.6.2, GDAL 3.13.3 (OSGeo4W).

```
asgiref==3.12.1
Django==6.1.2
django-filter==26.2
djangorestframework==3.18.3
djangorestframework-gis==1.3.0
psycopg==3.3.6
psycopg-binary==3.3.6
sqlparse==0.6.0
tzdata==2026.5
```

Libraries installed for this lab: djangorestframework 3.18.3, djangorestframework-gis 1.3.0, django-filter 26.2 (Django 6.1.2).
djangorestframework-gis 1.3.0 does not yet list Django 6.1 / Python 3.14 as tested, but everything in this lab worked with them.

## 3. Loading by view (Part 3)

| View | Districts | Size |
|---|---|---|
| `/api/districts/?format=json`, everything | 160 | 906 kB |
| The map as it opens, Islamabad at zoom 9 | 28 | 135 kB |
| Zoomed out to zoom 6 | 160 | 906 kB |
| Zoomed in on Lahore at zoom 11 | 3 | 21.3 kB |

Sizes are from Chrome's Network tab. Measurements were taken with the developer panel open, which made the map narrower than full screen. Zooming in from zoom 6 to 11, the request shrank step by step: 906 → 538 → 264 → 112 → 50.4 → 21.3 kB.

Other checks: `?province=Sindh` returned only Sindh districts; `?in_bbox=74.0,31.2,74.7,31.8` returned 4 districts around Lahore.

## 4. Facilities (Part 4)

`sqlmigrate` created `"geom" geometry(POINT,4326) NOT NULL` with `CREATE INDEX ... USING GIST ("geom")`. The district table from Lab 4 has `geometry(MULTIPOLYGON,4326)`: same SRID, same GiST spatial index, different geometry type.

Facilities added: NUST IGIS (school, H-12 Islamabad), PIMS Hospital (health, Islamabad), Lahore Water Point (water, Lahore).

## 5. The API refusing bad points (Part 5)

The valid POST of "IGIS, NUST" at `[72.9906, 33.6423]` returned **HTTP 201 Created** with `"district": "Islamabad"`.

| Test | Sent | Answer |
|---|---|---|
| 1 | `[64.0, 23.0]` (Arabian Sea) | 400 – `"geom": ["This point is not inside any district of Pakistan."]` |
| 2 | `"kind": "castle"` | 400 – `"kind": ["\"castle\" is not a valid choice."]` |
| 3 | `[33.6423, 72.9906]` (lat/lng swapped) | 400 – `"geom": ["This point is not inside any district of Pakistan."]` |

## 6. Collecting data from the map (Part 6)

1. **Point in the Arabian Sea:** not saved; the form showed *This point is not inside any district of Pakistan.* The server check works for the map too.
2. **Name `<img src=x onerror=alert(1)> Test`:** saved; in Look mode its popup showed the name as plain text. Nothing ran, because `escapeHtml` turned `<` into `&lt;`.
3. **`escapeHtml(p.name)` replaced by `p.name`:** opening the same popup showed an alert box "1": the stored name ran as JavaScript (stored cross-site scripting). `escapeHtml` was put back.
4. **Logged in to the admin, then added a facility:** saved normally ("Saved CSRF test 1, in Rawalpindi"). **With the `X-CSRFToken` line removed:** refused with *CSRF Failed: CSRF token missing.* The line was put back.

## 7. Answers to the questions

**1. Why does loading by view save so much at zoom 9 and so little at zoom 6? What would help at country scale?**
At zoom 9 the screen covers only the Islamabad area, so the bounding box touches 28 of 160 districts and the request was 135 kB instead of 906 kB. At zoom 6 the whole of Pakistan fits on screen, so the bounding box touches every district and the "filtered" request is the same 906 kB as everything. Filtering by view only helps when the view is smaller than the data. At the scale of the whole country, what helps is sending less detail rather than fewer features: simplified geometries for small zooms (e.g. `ST_Simplify` or pre-generalised boundaries per zoom level), fewer decimal places in coordinates, gzip compression of the response, or vector tiles (`ST_AsMVT`) so the browser only downloads tiles at the detail the zoom needs.

**2. The district is worked out each time a facility is sent instead of being stored. One advantage and one cost.**
Advantage: it can never be out of date. If a district boundary is corrected, every facility shows the new answer automatically, and there is no duplicated data to keep in sync. Cost: a spatial query (`ST_Contains`) runs every time a facility is sent. For a list of N facilities that is N extra queries, which gets slow as the table grows; a stored value would be read for free.

**3. The map stops you clicking in the sea, so why must the server check the point as well?**
Anything in the browser can be bypassed. Anyone can send a POST straight to `/api/facilities/` with the browsable API, curl or a script (as in Part 5), or edit the page's JavaScript in the developer tools. The server is the only place the rules cannot be skipped, so validation that matters must happen there. (In fact the map's bounds still allow a click in the sea, and only the server check refused it in Part 6.)

**4. Why did posting fail only after you logged in to the admin?**
Django REST Framework's session authentication checks the CSRF token only when the request comes from a logged-in user. Anonymous requests have no session for an attacker to abuse, so they are not checked. After logging in to the admin, the browser sends the session cookie with every request, so DRF requires the `X-CSRFToken` header to prove the request came from this site's own page. Without the header it returned *CSRF token missing*.

**5. What happened in step 3 of Part 6.4, and who would it affect on a real site?**
With `escapeHtml` removed, the facility name was inserted into the popup as HTML. The browser created the `<img>`, its `src` failed, and its `onerror` code ran, showing the alert "1". Because the name is stored in the database, this is stored XSS: it would run in the browser of **every** visitor who opens that popup, including administrators. Instead of an alert, real code could steal their session, act as them (for example, through the admin), or change the page.

**6. What must exist before this API can safely allow DELETE?**
Authentication and permissions: users must log in (Lab 6), and the API must check that the person deleting is allowed to, for example the facility's owner or a staff member. That needs an owner field on the facility recording who added it, permission classes on the viewset, and CSRF protection for logged-in sessions. Without these, anyone could delete everyone's data.

## 8. Extension (Part 7)

`DistanceToPointFilter` with `distance_filter_convert_meters = True`: `/api/facilities/?dist=25000&point=72.9906,33.6423` returns the facilities within 25 km of NUST. On the map, "Find within 25 km" draws a 25 km `L.circle` and lists the facilities found inside it. A click near Islamabad found 6 facilities (CSRF test 2, CSRF test 1, Rawalpindi Water Point, IGIS NUST, PIMS Hospital, NUST IGIS), all inside the purple circle; a facility near Gujar Khan, outside the circle, was correctly not listed.