MADA pavilion, tna_mada_pavilion.py: the form finding of the MADA ribbed tile vault, a two-lobed vault on 19 supports at different heights, with two unloaded octagonal openings.

Rebuilt from Block et al., "Ribbed Tile Vaulting", FABRICATE 2014: the form and force diagrams are traced from the published figure, the support heights read from its thrust network (page 25). The traced data is in the repository template_tiling: https://github.com/petrasvestartas/template_tiling/blob/main/data/templates/mada/mada_form_diagram.json

Checked against the traced pair: the largest angle deviation is 0.001 degrees and the crown is at 2.33 m.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
import json
from urllib.request import urlopen

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Scale
from compas.geometry import Translation
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_zmax
from compas_viewer import Viewer

# 1. data: the traced nodes and edges, the supports with their heights, the openings, the force densities and the bounds
url = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/mada/mada_form_diagram.json"
data = json.load(urlopen(url))
nodes = data["nodes"]

# 2. pattern: the traced edges and the closing lines between neighbouring supports
lines = [[[*nodes[u], 0], [*nodes[v], 0]] for u, v in data["edges"] + data["support_closing_edges"]]
form = FormDiagram.from_lines(lines)
vertex_of_xy = {tuple(round(c, 6) for c in form.vertex_attributes(key, "xy")): key for key in form.vertices()}
vertex = [vertex_of_xy[(round(x, 6), round(y, 6))] for x, y in nodes]
node = {key: i for i, key in enumerate(vertex)}

# 3. supports: 19 nodes with their heights, 12 on the floor and 7 on the wall and the facade
supports = [vertex[int(i)] for i in data["supports"]]
heights = [support["z"] for support in data["supports"].values()]
on_opening = [i for opening in data["openings"] for i in opening]
for key, z in zip(supports, heights):
    if node[key] not in on_opening:
        form.vertex_attributes(key, ["is_support", "z"], [True, z])

# 4. form diagram: the two octagons carry no load; the support inside one is set after update_boundaries, which drops an opening with one support
openings = [set(opening) for opening in data["openings"]]
for face in list(form.faces()):
    if {node[key] for key in form.face_vertices(face)} in openings:
        form.face_attribute(face, "_is_loaded", False)
form.update_boundaries()
for key, z in zip(supports, heights):
    if node[key] in on_opening:
        form.vertex_attributes(key, ["is_support", "z"], [True, z])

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

# 6. bounds: a minimum length on every form edge and a minimum force on every force edge, so no edge collapses
for edge, n in zip(edges, index):
    form.edge_attributes(edge, ["lmin", "hmin"], [data["lmin"][n], data["hmin"][n]])

# 7. horizontal equilibrium: the form and force edges turn until they are parallel
for alpha in (100, 50):
    horizontal_nodal(form, force, alpha=alpha, kmax=500)

# 8. vertical equilibrium: the highest node is at 2.33 m
form, scale = vertical_from_zmax(form, zmax=data["zmax"], kmax=300, xtol=1e-4, rtol=1e-6)
force.attributes["scale"] = scale

print("supports:", len(supports))
print("largest angle deviation:", max(form.edges_attribute("_a", keys=edges)))
print("force diagram scale:", scale)
print("height range:", min(form.vertices_attribute("z")), max(form.vertices_attribute("z")))
print("force range:", min(form.edges_attribute("_f", keys=edges)), max(form.edges_attribute("_f", keys=edges)))

# thrust network in 3D, form diagram in plan (green), force diagram next to it at the size of the plan (blue)
thrust = form.copy(cls=Mesh)
for face in list(form.faces_where(_is_loaded=False)):
    thrust.delete_face(face)
plan = thrust.copy()
plan.vertices_attribute("z", 0)
box, force_box = form.aabb(), force.aabb()
size = max(box.xsize, box.ysize) / max(force_box.xsize, force_box.ysize)
force.transform(Translation.from_vector([box.xmax + 1 - size * force_box.xmin, box.ymin - size * force_box.ymin, 0]) * Scale.from_factors([size] * 3))
vertexcolor = {key: Color.from_hex("#d62828") for key in supports}

viewer = Viewer()
viewer.scene.add(thrust, show_points=True, vertexcolor=vertexcolor, pointsize=8)
viewer.scene.add(plan, show_faces=False, linecolor=Color.from_hex("#2e9e4a"))
viewer.scene.add(force, show_faces=False, linecolor=Color.from_hex("#2a6fdb"))
viewer.show()
```
