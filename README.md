# Southeast Asia in motion

An animated overview of Southeast Asian tectonic evolution, from 45 million years ago to the present. Watch `Southeast-Asia.mp4` for the finished animation and see [Sources.md](Sources.md) for the geological references and context.

## Recreating the animation

The scripts currently assume a Linux environment with Python 3.9 or later, DejaVu Sans fonts installed under `/usr/share/fonts/truetype/dejavu`, and a writable `/tmp` directory.

1. Install the dependencies: `python -m pip install -r requirements.txt`.
2. Place the Natural Earth 1:10m coastline shapefile and its companion files at `~/.local/share/cartopy/shapefiles/natural_earth/physical/ne_10m_coastline.shp`.
3. Run `python prepare_map.py` to prepare `/tmp/land`, then run `python movie.py` to render `Southeast-Asia.mp4`. Rendering overwrites the existing video.

Run `python movie.py test` instead to render a contact sheet at `/tmp/test.jpg`.
