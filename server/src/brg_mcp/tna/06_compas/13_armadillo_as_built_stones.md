Armadillo vault, as-built stones, tna_armadillo_as_built_stones.py: the published thrust network of `mcp_brg_tna_compas_armadillo_vault` placed on the 399 cut stones of the Armadillo vault as built, loaded by their own weight.

Data: the form diagram and force densities read from Fig. 5 of Rippmann et al., AAG 2016 (as in `mcp_brg_tna_compas_armadillo_vault`), and the 399 as-built stones of compas_dem (`data/armadillo.obj`, https://github.com/BlockResearchGroup/compas_dem/blob/main/data/armadillo.obj), read into a compas_dem `BlockModel` as in its example https://blockresearchgroup.github.io/compas_dem/latest/examples/dem_armadillo.html.

Steps: the plan is fitted onto the bearing edges of the stones (turned 180 degrees, scaled 1.051: the drawing of Fig. 5 is 5 % small); every support goes to the bearing level of the stones above it; the load at each node is the vertical thickness of the stones there times the plan area of the node times 22.76 kN/m³ (limestone, 2320 kg/m³, Van Mele et al., IASS 2016); then `vertical_from_zmax` with the published force densities and the crown on the middle surface of the stones.

Result: 399 stones, 10.92 m³, 25.3 t, 222.4 kN on the network. With the published force densities the network hangs 0.25 m on average below the middle surface of the stones, and only 10 % of its nodes lie inside them: the published force diagram alone is not the shape that was built. `mcp_brg_tna_compas_armadillo_best_fit` fits it. The viewer shows the stones in grey and the network coloured by its height off their middle surface (blue below, red above).

The script runs step 1 (`mcp_brg_tna_compas_armadillo_vault`) first, so it is one file. Source: https://github.com/petrasvestartas/template_tiling/blob/main/examples/armadillo/02_as_built_stones.py

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_dem 0.6.0`, `compas_viewer 2.0.2`, `scipy 1.18.1`.

```python
import json
import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.files import OBJ
from compas.geometry import Line
from compas.geometry import Transformation
from compas_dem.elements import Block
from compas_dem.models import BlockModel
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_q
from compas_tna.equilibrium import vertical_from_zmax
from compas_viewer import Viewer
from scipy.spatial import cKDTree
from urllib.request import urlopen

URL = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/armadillo/armadillo_form_diagram.json"
# ==============================================================================
# Step 1 of the Armadillo vault (Block Research Group, Venice Biennale 2016): TNA form finding with compas_tna
# ==============================================================================

data = json.load(urlopen(URL))
nodes = data["nodes"]

# 1. pattern: the published triangulation, its edges between neighbouring supports included
lines = [[[*nodes[u], 0.0], [*nodes[v], 0.0]] for u, v in data["edges"]]
form = FormDiagram.from_lines(lines)
key = {tuple(round(c, 6) for c in form.vertex_coordinates(v)[:2]): v for v in form.vertices()}
vertex = [key[(round(x, 6), round(y, 6))] for x, y in nodes]
node = {v: i for i, v in enumerate(vertex)}

# 2. supports: the three linear supports and the internal touchdown, all on one springing level above the stone bearing
for i, support in data["supports"].items():
    form.vertex_attributes(vertex[int(i)], ["is_support", "z"], [True, support["z"]])

# 3. openings: the two holes carry no load; the free edges between supports become boundary faces
openings = [set(opening) for opening in data["openings"]]
for face in list(form.faces()):
    if {node[v] for v in form.face_vertices(face)} in openings:
        form.face_attribute(face, "_is_loaded", False)
form.update_boundaries()

# 4. force diagram: the dual, placed from the published force densities q
force = ForceDiagram.from_formdiagram(form)
edges = list(form.edges_where(_is_edge=True))
edge_index = {}
for n, (u, v) in enumerate(data["edges"]):
    edge_index[(vertex[u], vertex[v])] = edge_index[(vertex[v], vertex[u])] = n
index = [edge_index[edge] for edge in edges]
k_i = form.vertex_index()
xy = np.array(form.vertices_attributes("xy"))
force_k_i = force.vertex_index()
force_edges = [[force_k_i[a], force_k_i[b]] for a, b in force.ordered_edges(form)]
A = np.zeros((2 * len(force_edges) + 2, 2 * len(force_k_i)))
b = np.zeros(2 * len(force_edges) + 2)
for r, ((i, j), (u, v), n) in enumerate(zip(force_edges, edges, index)):
    du, dv = (xy[k_i[v]] - xy[k_i[u]]) * data["q"][n]
    A[2 * r, 2 * j], A[2 * r, 2 * i], b[2 * r] = 1, -1, du
    A[2 * r + 1, 2 * j + 1], A[2 * r + 1, 2 * i + 1], b[2 * r + 1] = 1, -1, dv
A[-2, 0] = A[-1, 1] = 1
solution = np.linalg.lstsq(A, b, rcond=None)[0].reshape(-1, 2)
for key_, i in force_k_i.items():
    force.vertex_attributes(key_, "xy", [solution[i, 1], -solution[i, 0]])

# 5. bounds: lmin on every form edge and hmin on every force edge, so nothing collapses or flips
for edge, n in zip(edges, index):
    length = form.edge_length(edge)
    form.edge_attributes(edge, ["lmin", "hmin"], [data["lmin_factor"] * length, data["hmin_factor"] * data["q"][n] * length])

# 6. horizontal equilibrium: the force diagram turns parallel to the published form diagram, which stays as drawn
for _ in range(10):
    horizontal_nodal(form, force, alpha=100, kmax=500)
angle = max(form.edges_attribute("_a", keys=edges))

# 7. vertical equilibrium: self-weight on the published horizontal forces, at the force scale fitted to the stones
vertical_from_q(form, scale=data["scale"], kmax=300, tol=1e-6)
force.attributes["scale"] = data["scale"]
print(f"1. TNA: largest angle form / force {angle:.3f} deg, crown {max(form.vertices_attribute('z')):.2f} m")

# ==============================================================================
# Step 2 of the Armadillo vault: the published thrust network of step 1 placed on the 399 as-built stones
# ==============================================================================

STONES = "https://raw.githubusercontent.com/BlockResearchGroup/compas_dem/main/data/armadillo.obj"
GAMMA = 22.76                                         # kN/m3, limestone 2320 kg/m3

# 1. the 399 stones, read as in the compas_dem example dem_armadillo.py: one Block of a BlockModel per stone
obj = OBJ(STONES)
obj.read()
model = BlockModel()
for name, (vertices, faces) in obj.objects.items():
    mesh = Mesh.from_vertices_and_faces(vertices, faces)
    mesh.name = name
    model.add_element(Block.from_mesh(mesh))
stones = [block.modelgeometry for block in model.elements()]
V = np.array(obj.vertices)
triangles = np.array([[f[0], f[i], f[i + 1]] for f in obj.faces for i in range(1, len(f) - 1)])
T = V[triangles]
volume = abs(np.einsum("ij,ij->i", T[:, 0], np.cross(T[:, 1], T[:, 2])).sum()) / 6
print(f"2. stones: {len(stones)}, {volume:.2f} m3, {volume * GAMMA / 9.81:.1f} t, z {V[:, 2].min():.3f} - {V[:, 2].max():.3f} m")

# 2. plan: similarity fit (turn, scale, shift) of the support nodes onto the bearing edges of the stones
supports = list(form.vertices_where(is_support=True))
S = np.array(form.vertices_attributes("xy", keys=supports))
bearing = V[V[:, 2] < V[:, 2].min() + 0.1]
tree = cKDTree(bearing[:, :2])
R, c, t = np.array([[-1.0, 0.0], [0.0, -1.0]]), 1.0, bearing[:, :2].mean(0) + S.mean(0)
for _ in range(100):
    _, nearest = tree.query((c * S @ R.T) + t)
    P, Q = S - S.mean(0), bearing[nearest, :2] - bearing[nearest, :2].mean(0)
    U, s, Wt = np.linalg.svd(P.T @ Q)
    R = (U @ Wt).T
    c = s.sum() / (P**2).sum()
    t = bearing[nearest, :2].mean(0) - c * R @ S.mean(0)
distance, _ = tree.query((c * S @ R.T) + t)
M = np.eye(4)
M[:2, :2], M[:2, 3] = c * R, t
form.transform(Transformation.from_matrix(M.tolist()))
print(f"   plan: turn {np.degrees(np.arctan2(R[1, 0], R[0, 0])):.1f} deg, scale {c:.3f}, supports to stones {np.sqrt((distance**2).mean()):.2f} m rms")

# 3. springing: every support on the bearing level of the three stone corners next to it
for v in supports:
    _, nearest = tree.query(form.vertex_attributes(v, "xy"), k=3)
    form.vertex_attribute(v, "z", float(bearing[nearest, 2].mean()))
for v in form.vertices_where(is_support=False):
    form.vertex_attribute(v, "z", 0.0)

# 4. the stones at every node: lowest and highest hit of a vertical ray (intrados, extrados), nan where it misses
def ray(xy):
    a, b, c_ = T[:, 0], T[:, 1], T[:, 2]
    e1, e2 = (b - a)[:, :2], (c_ - a)[:, :2]
    det = e1[:, 0] * e2[:, 1] - e1[:, 1] * e2[:, 0]
    det = np.where(np.abs(det) < 1e-12, np.nan, det)
    d = xy[:, None, :] - a[None, :, :2]
    u = (d[..., 0] * e2[:, 1] - d[..., 1] * e2[:, 0]) / det
    w = (e1[:, 0] * d[..., 1] - e1[:, 1] * d[..., 0]) / det
    inside = (u >= 0) & (w >= 0) & (u + w <= 1)
    z = a[:, 2] + u * (b - a)[:, 2] + w * (c_ - a)[:, 2]
    with np.errstate(invalid="ignore"):
        low, high = np.where(inside, z, np.inf).min(1), np.where(inside, z, -np.inf).max(1)
    return np.where(np.isfinite(low), low, np.nan), np.where(np.isfinite(high), high, np.nan)

vertices = list(form.vertices())
XY = np.array(form.vertices_attributes("xy"))
zb, zt = ray(XY)
is_free = np.array([not form.vertex_attribute(v, "is_support") for v in vertices])
has = is_free & np.isfinite(zb) & (zt - zb > 0.02) & (zt - zb < 0.4)  # one stone layer, not an edge or a steep leg wall
zmid = (zb + zt) / 2

# 5. loads: vertical stone thickness (nearest sampled node where the ray misses) x plan area x unit weight
thickness = np.where(has, zt - zb, np.nan)
_, nearest = cKDTree(XY[has]).query(XY)
thickness = thickness[has][nearest]
k_i = form.vertex_index()
area = np.zeros(len(vertices))
for face in form.faces_where(_is_loaded=True):
    loop = form.face_vertices(face)
    x, y = XY[[k_i[v] for v in loop]].T
    for v in loop:
        area[k_i[v]] += 0.5 * abs(np.dot(x, np.roll(y, -1)) - np.dot(y, np.roll(x, -1))) / len(loop)
load = GAMMA * thickness * area
for v in vertices:
    form.vertex_attributes(v, ["px", "py", "pz", "t"], [0.0, 0.0, float(load[k_i[v]]), 0.0])
print(f"   loads: thickness {thickness.min():.2f} - {thickness.max():.2f} m, plan {area.sum():.1f} m2, self-weight {load.sum():.1f} kN")

# 6. published force densities, crown on the as-built middle surface
crown = float(np.nanmax(zmid[has]))
form, scale = vertical_from_zmax(form, crown, kmax=300, xtol=1e-4, rtol=1e-6, density=0.0)
z = np.array(form.vertices_attribute("z"))
deviation = (z - zmid)[has]
inside = ((z >= zb) & (z <= zt))[has].mean()
print(f"   published q: crown {crown:.2f} m, network - stone middle {deviation.mean():+.2f} m mean, {np.abs(deviation).max():.2f} m max, {100 * inside:.0f} % of the nodes inside the stones")

# viewer: the stones in grey, the published network coloured by its height off the middle surface of the stones

def ramp(i):
    """blue below the stone middle surface, red above, grey on it."""
    return Color.from_i(min(1.0, max(0.0, 0.5 + i / 0.8)))

viewer = Viewer()
box = form.aabb()
viewer.renderer.camera.target = [box.xmin + box.xsize / 2, box.ymin + box.ysize / 2, 1.5]
viewer.renderer.camera.position = [box.xmin + box.xsize / 2, box.ymin - 1.05 * box.ysize, 0.8 * box.ysize]
group = viewer.scene.add_group(name="stones")
for stone in stones:
    group.add(stone, facecolor=Color.grey().lightened(50), linecolor=Color.grey(), opacity=0.5)
network = viewer.scene.add_group(name="published thrust network, height off the stones")
for u, v in form.edges_where(_is_edge=True):
    i, j = k_i[u], k_i[v]
    e = np.nanmean([z[i] - zmid[i] if has[i] else np.nan, z[j] - zmid[j] if has[j] else np.nan])
    network.add(Line(*form.edge_coordinates((u, v))), linecolor=ramp(0.0 if np.isnan(e) else e), linewidth=2)
viewer.show()
```
