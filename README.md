# tx_mh370_research
Playing around with GIS data to 'find' MH370.

<img width="1041" height="816" alt="mh370-qgis" src="https://github.com/user-attachments/assets/475a7576-5788-4884-83f3-fa04d8118778" />

## goals
the aim of this repo is to allow for programmatic search and download of satellite imagery from open data portals in order to identify direct or indirect signals of flight MH370 (reg: 9M-MRO). We can use Python to interact with portals such as NASA's EARTHDATA (using `earthaccess`: https://earthaccess.readthedocs.io/en/stable/) and EUMETSAT (using `eumdac`: https://user.eumetsat.int/resources/user-guides/eumetsat-data-access-client-eumdac-guide).

The constraints on the data search are below:

Spatial - a fan-shaped polygon that tapers outwards towards the south, drawn between:
* Northernmost point: last military radar contact near: 6.59N, 96.34E
* Southernmost point: approx 7th arc maximum fuel range limit of a Boeing 777: -41S, 85E
* approx wkt geometry: `POLYGON ((97 7, 94 8, 84 -42, 102 -31, 108 -17, 99 -12, 95 -1, 97 7))`

Temporal (all UTC):
* 2014-03-07 18:22:12.000Z (start. last military radar contact)
* 2014-03-08 00:19:29.000Z (end. 7th arc log-on request, initiated by aircraft. assumed to have been triggered by 2nd engine flaming-out / fuel exhaustion, & plane in descent)

## requirements
Linux (or WSL), `uv`, Python, `ncview`, GIS software

```bash
# uv (may need to restart terminal after install)
curl -LsSf https://astral.sh/uv/install.sh | sh
# setup, including python
uv sync
cp .env.example .env
# ncview
sudo apt install ncview
```

## data sources
**METEOSAT-7 "MVIRI Level 1.5 Climate Data Record Release 2 - MFG - 57 degree"**

Product link: https://data.eumetsat.int/product/EO:EUM:DAT:0881

March 7th 2014 link (requires EUMETSAT login + free data license to download): https://data.eumetsat.int/data/map/EO:EUM:DAT:0881?start=2014-03-07T18:00:00.000Z&end=2014-03-07T23:54:00.000Z&facets=sat%7CMETEOSAT7&sort=start,time,0

Datasets:
```bash
# auth first
uv run --env-file .env eumdac auth

# download to data dir
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403080000_201403080030_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403072330_201403080000_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403072300_201403072330_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403072230_201403072300_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403072200_201403072230_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403072130_201403072200_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403071830_201403071900_0200 -o data/METEOSAT7
uv run --env-file .env eumdac download --collection EO:EUM:DAT:0881 --product MVIRI_FCDR-EASY_L15_MET7-E5700_201403071800_201403071830_0200 -o data/METEOSAT7
```

**SUOMI NPP "VIIRS/NPP Day/Night Band 6-Min L1B Swath 750 m"**

Product link: https://www.earthdata.nasa.gov/data/catalog/laads-vnp02dnb-2

March 7th 2014 link: https://search.earthdata.nasa.gov/search/granules?p=C2105091380-LAADS&pg[0][v]=f&pg[0][gsk]=-start_date&sb[0]=92.88022%2C2.23949%2C103.96627%2C8.16488&qt=2014-03-07T00%3A00%3A00.000Z%2C2014-03-07T23%3A59%3A59.999Z&fi=VIIRS&fpj=Suomi-NPP&lat=5.192588212820651&long=96.76011216924792&zoom=6.253000607899035

Dataset: `VNP02DNB.A2014066.1854.002.2021021045509.nc`
