Striatus bridge, tna_striatus_bridge.py: the form finding of Striatus (Block Research Group and ZHA CODE, with incremental3D and Holcim, Venice 2021), an unreinforced, dry-assembled footbridge of 3D-printed concrete blocks with a 16 m span, its thrust taken by steel ties between the five feet.

The form diagram is the plan of the deck as built: the middle surface of the 16 printed deck blocks, 256 quads subdivided once (1173 nodes, 1024 faces), with the as-built heights, the deck thickness and the weight of the 37 balustrade blocks as point loads on the open edges. As in Dell'Endice et al. 2023, the deck is a thrust network on its own: the balustrades add only their weight. The five arm ends rest on the supports (45 nodes). Horizontal equilibrium starts from the dual force diagram and lets the form diagram move a little (alpha 95), so form and force edges turn parallel. The force scale of the vertical equilibrium is the least-squares fit to the deck as built. The data is derived from the as-built model and is in the repository template_tiling: https://github.com/petrasvestartas/template_tiling/blob/main/data/templates/striatus/striatus_form_diagram.json

Checked: the largest angle between form and force edges is 1.18 degrees, the form diagram moves 0.21 m at most, and the thrust network is 0.11 m RMS from the deck as built. Sources: Bhooshan et al., "Design and fabrication of Striatus", Architecture, Structures and Construction, 2022; Dell'Endice et al., Engineering Structures 292, 2023. The design from scratch with a spine graph is `mcp_brg_tna_compas_striatus_skeleton`.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_viewer 2.0.2`.

```python
import json
from urllib.request import urlopen

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Line
from compas.geometry import Scale
from compas.geometry import Translation
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_q
from compas_viewer import Viewer
from scipy.optimize import minimize_scalar

URL = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/striatus/striatus_form_diagram.json"


data = json.load(urlopen(URL))
built = np.array(data["vertices"])  # the deck's middle surface as built, in metres

# 1. pattern: the deck blocks' quads in plan
form = FormDiagram.from_vertices_and_faces(built.tolist(), data["faces"])

# 2. loads: the deck's own weight from its thickness, the balustrade blocks as point loads on the open edges, in kN
for vertex, t in zip(form.vertices(), data["thickness"]):
    form.vertex_attribute(vertex, "t", t)
for vertex, load in data["balustrade_loads"].items():
    form.vertex_attribute(int(vertex), "pz", load)

# 3. supports: the five arm ends on the steel footings, at their height as built
for vertex in data["supports"]:
    form.vertex_attribute(vertex, "is_support", True)
form.update_boundaries()
edges = list(form.edges_where(_is_edge=True))

# 4. horizontal equilibrium: the dual force diagram, the form diagram allowed to move a little (alpha 95)
force = ForceDiagram.from_formdiagram(form)
for edge in edges:
    form.edge_attribute(edge, "lmin", 0.3 * form.edge_length(edge))
for _ in range(60):
    horizontal_nodal(form, force, alpha=95, kmax=200)
angle = max(form.edges_attribute("_a", keys=edges))
moved = np.linalg.norm(np.array(form.vertices_attributes("xy")) - built[:, :2], axis=1)

# 5. vertical equilibrium: self-weight on the horizontal forces, the force scale fitted to the deck as built
free = [vertex for vertex in form.vertices() if not form.vertex_attribute(vertex, "is_support")]


def deviation(log_scale):
    vertical_from_q(form, scale=np.exp(log_scale), density=data["density"], kmax=300, tol=1e-6)
    z = np.array(form.vertices_attribute("z", keys=free))
    return np.sqrt(np.mean((z - built[free, 2]) ** 2))


fit = minimize_scalar(deviation, bounds=(np.log(0.1), np.log(100.0)), method="bounded")
rms = deviation(fit.x)
force.attributes["scale"] = scale = float(np.exp(fit.x))
z = np.array(form.vertices_attribute("z", keys=free))
print(f"1. TNA: largest angle form / force {angle:.2f} deg, plan moved {moved.max():.2f} m at most")
print(f"   force scale {scale:.2f}, {rms:.3f} m RMS ({np.abs(z - built[free, 2]).max():.2f} m at most) from the deck as built")
print(f"   crown {z.max():.2f} m, as built {built[:, 2].max():.2f} m; reactions {sum(form.vertices_attribute('_rz', keys=data['supports'])):.0f} kN")

# viewer: the deck as built in grey, the thrust network, the form diagram in plan and the force diagram beside it

# colours: one ramp from the lowest to the highest horizontal force, the same on a form edge and its force edge
force_edges = list(force.ordered_edges(form))
forces = [scale * force.edge_length(edge) for edge in force_edges]
low, high = min(forces), np.percentile(forces, 99)


def ramp(i):
    """compas Color.from_i, blue low to red high, its bright yellow darkened a little so it reads on white."""
    i = min(1.0, i)
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


colors = [ramp((h - low) / (high - low)) for h in forces]
print(f"horizontal forces from {low:.2f} kN (blue) to {high:.2f} kN (red, 99th percentile)")

box = form.aabb()
floor = box.zmin - 3.0
force_box = force.aabb()
size = max(box.xsize, box.ysize) / max(force_box.xsize, force_box.ysize)
to_side = Translation.from_vector([box.xmax + 1.5 - size * force_box.xmin, box.ymin - size * force_box.ymin, floor])
force = force.transformed(to_side * Scale.from_factors([size, size, size]))

viewer = Viewer()
viewer.config.renderer.show_grid = False
viewer.renderer.camera.target = [box.xmax + 1.0, box.ymin + box.ysize / 2, floor + 1.0]
viewer.renderer.camera.position = [box.xmax + 1.0, box.ymin - 1.3 * box.xsize, 1.5 * box.xsize]
deck = Mesh.from_vertices_and_faces(built.tolist(), data["faces"])
viewer.scene.add(deck, name="deck as built", facecolor=Color.grey().lightened(50), show_lines=False, opacity=0.5)
network = viewer.scene.add_group(name="thrust network")
plan = viewer.scene.add_group(name="form diagram")
dual = viewer.scene.add_group(name="force diagram")
for (u, v), (a_, b_), color in zip(edges, force_edges, colors):
    a, b = form.edge_coordinates((u, v))
    network.add(Line(a, b), linecolor=color, linewidth=2)
    plan.add(Line([a[0], a[1], floor], [b[0], b[1], floor]), linecolor=color)
    dual.add(Line(*force.edge_coordinates((a_, b_))), linecolor=color)

viewer.show()
```
