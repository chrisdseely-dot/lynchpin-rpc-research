# Lynchpin RPC Research — 4D Polytope Explorer

Self-contained browser application. No Three.js, WebGL, CDN, npm, or network dependency.

## GitHub Pages
The repository includes an automated GitHub Actions workflow that publishes the contents of this folder as the site root.

## Geometry
The app generates the 600-cell from its standard 4D coordinate set, builds its edge graph, enumerates its 600 tetrahedral facets, and constructs the dual 120-cell vertex/edge graph from shared triangular facets.

Expected counts:
- 600-cell: 120 vertices, 720 edges, 1,200 triangular faces, 600 tetrahedral cells.
- 120-cell: 600 vertices, 1,200 edges, 720 pentagonal faces, 120 dodecahedral cells.

The dual 120-cell's vertex and edge counts are generated directly from the 600-cell tetrahedral facets and their shared triangular faces. The face/cell counts for the dual are reported as dual incidence counts, not independently tessellated 3D boundary objects.

## Controls
Choose 600-cell, 120-cell, or overlay; adjust six 4D rotation planes; orbit the 3D projection by dragging; zoom with wheel.

## Scientific scope
This is a coordinate-and-incidence reconstruction and 3D projection of standard regular 4-polytopes. It does not by itself establish the separate RPC physical interpretation or prove that a particular Lynchpin mechanical arrangement realizes either polytope. Those are distinct hypotheses requiring explicit mapping and tests.

## Run locally
Open `index.html` directly or host this folder with any static web host.
