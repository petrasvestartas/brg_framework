Armadillo vault, tna_armadillo_vault.py: the form finding of the Armadillo vault (Venice Biennale 2016), a cut-stone shell of 399 voussoirs on three linear supports and one internal touchdown, with two openings.

Rebuilt from Rippmann et al., "The Armadillo Vault: Computational design and digital fabrication of a freeform stone shell", Advances in Architectural Geometry 2016: the form diagram (710 nodes, 1989 edges, 46 supports) and the force diagram are read from the vector drawing of Fig. 5; the force densities are the published force edges in kN over their form edges in m. The heights are fitted to the 399 as-built stones of compas_dem (`data/armadillo.obj`): the springing level (0.48 m above the stones' bearing) and the force scale are the least-squares fit to the stones' middle surface, 0.16 m RMS. The data is in the repository template_tiling: https://github.com/petrasvestartas/template_tiling/blob/main/data/templates/armadillo/armadillo_form_diagram.json

Checked against the published pair: the form diagram stays as drawn, the largest angle deviation is 0.06 degrees and the force edges are within 0.04 kN on average of the published ones.

Next steps on the stones as built: `mcp_brg_tna_compas_armadillo_as_built_stones`, `mcp_brg_tna_compas_armadillo_best_fit`, `mcp_brg_tna_compas_armadillo_tessellation`, `mcp_brg_tna_compas_armadillo_best_fit_fixed_form`.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_viewer 2.0.2`.

```python
import json
from urllib.request import urlopen

import numpy as np
from compas.colors import Color
from compas.geometry import Line
from compas.geometry import Scale
from compas.geometry import Translation
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_q
from compas_viewer import Viewer

# 1. data: the published nodes and edges, the supports, the openings, the force densities and the bounds
url = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/armadillo/armadillo_form_diagram.json"
data = json.load(urlopen(url))
nodes = data["nodes"]

# 2. pattern: the published triangulation, its edges between neighbouring supports included
lines = [[[*nodes[u], 0], [*nodes[v], 0]] for u, v in data["edges"]]
form = FormDiagram.from_lines(lines)
vertex_of_xy = {tuple(round(c, 6) for c in form.vertex_attributes(key, "xy")): key for key in form.vertices()}
vertex = [vertex_of_xy[(round(x, 6), round(y, 6))] for x, y in nodes]
node = {key: i for i, key in enumerate(vertex)}

# 3. supports: 46 nodes on the three linear supports and the internal touchdown, all on one springing level
supports = [vertex[int(i)] for i in data["supports"]]
for key, support in zip(supports, data["supports"].values()):
    form.vertex_attributes(key, ["is_support", "z"], [True, support["z"]])

# 4. form diagram: the two openings carry no load; the free edges between supports become boundary faces
openings = [set(opening) for opening in data["openings"]]
for face in list(form.faces()):
    if {node[key] for key in form.face_vertices(face)} in openings:
        form.face_attribute(face, "_is_loaded", False)
form.update_boundaries()

# 5. force diagram: the dual, each force edge the form edge turned by 90 degrees and scaled by its force density q
force = ForceDiagram.from_formdiagram(form)
edges = list(form.edges_where(_is_edge=True))
index_of_edge = {}
for n, (u, v) in enumerate(data["edges"]):
    index_of_edge[vertex[u], vertex[v]] = index_of_edge[vertex[v], vertex[u]] = n
index = [index_of_edge[edge] for edge in edges]
form_index = form.vertex_index()
force_index = force.vertex_index()
xy = np.array(form.vertices_attributes("xy"))
A = np.zeros((2 * len(edges) + 2, 2 * len(force_index)))
b = np.zeros(2 * len(edges) + 2)
for row, ((i, j), (u, v), n) in enumerate(zip(force.ordered_edges(form), edges, index)):
    i, j = force_index[i], force_index[j]
    b[2 * row : 2 * row + 2] = (xy[form_index[v]] - xy[form_index[u]]) * data["q"][n]
    A[2 * row, 2 * j], A[2 * row, 2 * i] = 1, -1
    A[2 * row + 1, 2 * j + 1], A[2 * row + 1, 2 * i + 1] = 1, -1
A[-2, 0] = A[-1, 1] = 1
solution = np.linalg.lstsq(A, b, rcond=None)[0].reshape(-1, 2)
for key, i in force_index.items():
    force.vertex_attributes(key, "xy", [solution[i, 1], -solution[i, 0]])

# 6. bounds: a minimum length on every form edge and a minimum force on every force edge, so no edge collapses or flips
for edge, n in zip(edges, index):
    length = form.edge_length(edge)
    form.edge_attributes(edge, ["lmin", "hmin"], [data["lmin_factor"] * length, data["hmin_factor"] * data["q"][n] * length])

# 7. horizontal equilibrium: the force edges turn parallel to the form edges, the form diagram stays as published
for _ in range(10):
    horizontal_nodal(form, force, alpha=100, kmax=500)

# 8. vertical equilibrium: self-weight at the force scale fitted to the stones as built
scale = data["scale"]
vertical_from_q(form, scale=scale, kmax=300, tol=1e-6)
force.attributes["scale"] = scale

print("supports:", len(supports))
print("largest angle deviation:", max(form.edges_attribute("_a", keys=edges)))
print("force diagram scale:", scale)
print("height range:", min(form.vertices_attribute("z")), max(form.vertices_attribute("z")))

# thrust network in 3D, form diagram in plan and force diagram beside it, every edge coloured by its horizontal force
force_edges = list(force.ordered_edges(form))
forces = [scale * force.edge_length(edge) for edge in force_edges]
low, high = min(forces), np.percentile(forces, 99)
colors = [Color.from_i(min(1.0, (h - low) / (high - low))) for h in forces]
box, force_box = form.aabb(), force.aabb()
size = max(box.xsize, box.ysize) / max(force_box.xsize, force_box.ysize)
force.transform(Translation.from_vector([box.xmax + 1 - size * force_box.xmin, box.ymin - size * force_box.ymin, 0]) * Scale.from_factors([size] * 3))

viewer = Viewer()
for (u, v), force_edge, color in zip(edges, force_edges, colors):
    a, b = form.edge_coordinates((u, v))
    viewer.scene.add(Line(a, b), linecolor=color, linewidth=2)
    viewer.scene.add(Line([a[0], a[1], 0], [b[0], b[1], 0]), linecolor=color)
    viewer.scene.add(Line(*force.edge_coordinates(force_edge)), linecolor=color)
viewer.show()
```
