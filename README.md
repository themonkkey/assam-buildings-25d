# Assam Building Flood 2.5D

Flood at every building in two Nalbari (Assam) windows on the 18 June 2022 peak. MODEL output, not observed water at each house.

Live: https://themonkkey.github.io/assam-buildings-25d/
Part of the Assam Twin: https://themonkkey.github.io/assam-twin/

## What is on the page
- Buildings: footprints OSM + Microsoft + Google Open Buildings; heights Google Open Buildings 2.5D Temporal (2022) where measured, else estimated.
- Flood water and depth: Sentinel-1 radar water + FwDET depth on FABDEM 30 m; water carried up to 300 m from radar-seen water. "Depth map" view shows depth bands.
- Trees: Meta/WRI Global Canopy Height 1 m (one crown per height peak).
- Roads, rail, facilities, place names: OpenStreetMap (ODbL). Village names and outlines: Census 2011 (SHRUG pc11).
- Land cover: our Sentinel-2 kharif 2022 model (30 m), MODEL.
- ILDAS (WCAI v1.0, 0.1 deg daily): flooded share, river depth, streamflow, rain for the cell the window sits in. MODEL.
- Omkar's flood-hazard method: GloFAS v4 river cells vs 2/5/10-year Gumbel levels, district score S1. MODEL.
- Ground image: Sentinel-2 L2A true colour (Nov 2022).

Every assumption and display choice is listed on the page under "Sources and assumptions".

## Controls
Mouse: orbit / zoom. Keyboard drone: W A S D move, Q / E down / up, arrows turn / tilt, Shift fast (click the map first).

## Build
Generated from the assam-3d project: `src/sim25d_export.py`, `src/sim25d_context.py`, `src/sim25d_ildas.py`, `src/sim25d_omkar.py` write `data/`. Static site, no build step.
