# Wall Climb geometry

Each map has two plain text tables with tab-separated columns, an ASCII header and LF line endings. They contain coordinates and numeric identifiers only. No scripts or compressed content are embedded.

* [hulls.txt](de_dust2/hulls.txt) lists the ordered points of each convex hull in world coordinates.
* [triangles.txt](de_dust2/triangles.txt) lists the mesh and triangle identifiers and the three vertices A, B and C for each spatial cell.

The cell key is floor(x / 256) * 4096 + floor(y / 256). Triangles crossing cells appear in each applicable cell. The reader deduplicates them by mesh and triangle ID. Coordinate precision preserves the original 32-bit floating-point values.
