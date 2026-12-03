Armadillo vault, best fit with fixed form, tna_armadillo_best_fit_fixed_form.py: best-fit TNA of the Armadillo vault as the Block Research Group ran it: the published form diagram fixed, only the force distribution fitted to the as-built stones.

Procedure from Rippmann et al., AAG 2016, section 3.1, Van Mele et al., IASS 2016, sections 2.2 to 2.4, and the best-fit algorithm of Van Mele et al. in Shell Structures for Architecture, chapter 13. Data as in `mcp_brg_tna_compas_armadillo_as_built_stones`.

Steps: the published form diagram, placed on the stones, stays fixed. The force densities stay reciprocal throughout, q = s q0 + N a, with N the null space of the horizontal equilibrium of every free node and of the internal touchdown as a whole. The optimal scale s comes first (chapter 13.4.3), then a damped Gauss-Newton loop on s and a fits the network to the middle surface of the stones (chapter 13.5).

Result: 625 independent force densities. The published force diagram is 31.6 cm RMS off the middle surface of the stones, scaled by 0.92 23.8 cm, best fit 8.9 cm with 295 of 604 nodes inside the stones: with the plan held as published, the stones cannot be reached, which is why `mcp_brg_tna_compas_armadillo_best_fit` lets the plan move. The fit takes force out near the linear supports B and C (x 0.72 and x 0.75) and adds a little near the touchdown D (x 1.07). The viewer shows the network on the stones, and the scaled published and best-fit force diagrams side by side, every edge coloured by fitted over published force (blue less, red more).

The script runs steps 1 and 2 first, so it is one file. Source: https://github.com/petrasvestartas/template_tiling/blob/main/examples/armadillo/05_best_fit_fixed_form.py

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_dem 0.6.0`, `compas_viewer 2.0.2`, `scipy 1.18.1`.

```python
import json
import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.files import OBJ
from compas.geometry import Line
from compas.geometry import Rotation
from compas.geometry import Scale
from compas.geometry import Transformation
from compas.geometry import Translation
from compas.matrices import connectivity_matrix
from compas_dem.elements import Block
from compas_dem.models import BlockModel
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_q
from compas_tna.equilibrium import vertical_from_zmax
from compas_viewer import Viewer
from compas_viewer.scene import Tag
from scipy.linalg import null_space
from scipy.sparse import diags
from scipy.sparse.linalg import splu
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

# ==============================================================================
# Step 5 of the Armadillo vault: best-fit TNA as Block Research Group ran it, with the published form diagram fixed
# ==============================================================================

ITERATIONS = 200
force.transform(Rotation.from_axis_and_angle([0, 0, 1], np.arctan2(R[1, 0], R[0, 0])))  # turned with the form

# 1. the fixed plan: connectivity, horizontal equilibrium of the free nodes and of the touchdown as a whole
k_i = form.vertex_index()
edges = list(form.edges_where(_is_edge=True))
C = connectivity_matrix([(k_i[u], k_i[v]) for u, v in edges], "csr")
fixed = [k_i[v] for v in form.vertices_where(is_support=True)]
free = [i for i in range(form.number_of_vertices()) if i not in set(fixed)]
Ci, Cf = C[:, free], C[:, fixed]
xyz = np.array(form.vertices_attributes("xyz"))
box = form.aabb()
center = np.array([box.xmin + box.xsize / 2, box.ymin + box.ysize / 2])
touchdown = np.zeros(len(xyz))
touchdown[[i for i in fixed if np.linalg.norm(xyz[i, :2] - center) < 3.0]] = 1.0
TD = touchdown @ C.T
dx, dy = C @ xyz[:, 0], C @ xyz[:, 1]
H = np.vstack([(Ci.T @ diags(dx)).toarray(), (Ci.T @ diags(dy)).toarray(), TD * dx, TD * dy])
N = null_space(H)
q0 = np.array(form.edges_attribute("q", keys=edges))
q0 = N @ (N.T @ q0)                                   # the published q, exactly reciprocal
qmin = 1e-3 * np.median(q0)
zfix, p = xyz[fixed, 2], load[free]

# 2. target: the stone middle surface; where a vertical ray misses the stones, a smooth (harmonic) fill
target = np.where(has, zmid, np.nan)
target[fixed] = zfix
unknown = np.flatnonzero(np.isnan(target))
target[unknown] = np.nanmean(zmid[has])
neighbors = [[k_i[n] for n in form.vertex_neighbors(v)] for v in form.vertices()]
for _ in range(500):
    target[unknown] = [target[neighbors[i]].mean() for i in unknown]
target, weight = target[free], np.where(has[free], 1.0, 0.2)

def heights(q):
    lu = splu((Ci.T @ diags(q) @ Ci).tocsc())
    return lu.solve(p - Ci.T @ (q * (Cf @ zfix))), lu

def residual(a):
    q = a[0] * q0 + N @ a[1:]
    z, _ = heights(np.maximum(q, qmin))
    return np.concatenate([weight * (z - target), 50 * np.minimum(q - qmin, 0), 1e-3 * a[1:]])

def jacobian(a):
    q = a[0] * q0 + N @ a[1:]
    z, lu = heights(np.maximum(q, qmin))
    zz = np.zeros(len(xyz))
    zz[free], zz[fixed] = z, zfix
    basis = np.hstack([q0[:, None], N])
    dz = -lu.solve((Ci.T @ diags(C @ zz)) @ basis)
    return np.vstack([weight[:, None] * dz, 50 * (q < qmin)[:, None] * basis, np.hstack([np.zeros((N.shape[1], 1)), 1e-3 * np.eye(N.shape[1])])])

def report(name, q):
    z, _ = heights(q)
    e = (z - target)[has[free]]
    inside = ((z >= zb[free]) & (z <= zt[free]))[has[free]]
    print(f"   {name}: {100 * np.sqrt(np.mean(e**2)):.1f} cm rms off the stone middle surface, {inside.sum()} of {inside.size} nodes inside the stones")

# 3. scale optimisation (ch. 13.4.3): z(s) = a / s + b is linear in 1 / s
lu = splu((Ci.T @ diags(q0) @ Ci).tocsc())
za, zb_ = lu.solve(p), -lu.solve(Ci.T @ (q0 * (Cf @ zfix)))
scale = 1.0 / (np.sum(weight**2 * za * (target - zb_)) / np.sum(weight**2 * za**2))
print(f"5. best fit with the form diagram fixed, {N.shape[1]} independent force densities")
report("published force diagram", q0)
report(f"published force diagram x {scale:.2f}", scale * q0)

# 4. force densities (ch. 13.5), damped Gauss-Newton on s and a
a = np.zeros(1 + N.shape[1])
a[0] = scale
r = residual(a)
damping = 1e-2
for _ in range(ITERATIONS):
    J = jacobian(a)
    JtJ, g = J.T @ J, J.T @ r
    while damping < 1e8:
        step = np.linalg.solve(JtJ + damping * np.diag(np.diag(JtJ) + 1e-12), -g)
        r_new = residual(a + step)
        if r_new @ r_new < r @ r:
            a, r, damping = a + step, r_new, max(damping / 3, 1e-7)
            break
        damping *= 4
q = np.maximum(a[0] * q0 + N @ a[1:], qmin)
report("best-fit force diagram", q)

# 5. the redistribution: fitted over scaled published horizontal force, per edge and summed per support region
ratio = q / (scale * q0)
xy = xyz[:, :2]
midpoints = np.array([(xy[k_i[u]] + xy[k_i[v]]) / 2 for u, v in edges])
supports = xyz[fixed, :2]
S = supports - center
inner = np.linalg.norm(S, axis=1) < 3.0
leg = ~inner & (S[:, 1] > 0)
region = {"A": leg, "B": ~inner & ~leg & (S[:, 0] > 0), "C": ~inner & ~leg & (S[:, 0] < 0), "D": inner}
nearest = np.argmin(np.linalg.norm(midpoints[:, None] - supports[None], axis=2), axis=1)
distance = np.min(np.linalg.norm(midpoints[:, None] - supports[None], axis=2), axis=1)
for name, mask in region.items():
    near = mask[nearest] & (distance < 2.0)
    print(f"   edges within 2 m of {name}: force x {np.median(ratio[near]):.2f} (median), x {np.percentile(ratio[near], 10):.2f} - {np.percentile(ratio[near], 90):.2f}")
far = distance > 4.0
print(f"   edges more than 4 m from a support (the crown and the arches): force x {np.median(ratio[far]):.2f} (median)")

# 6. compas_tna vertical equilibrium and reactions from the fitted q
for edge, q_ in zip(edges, q):
    form.edge_attribute(edge, "q", float(q_))
vertical_from_q(form, scale=1.0, density=0.0, kmax=100, tol=1e-6)
reaction = -np.array(form.vertices_attributes(["_rx", "_ry", "_rz"], keys=list(form.vertices_where(is_support=True))))
published = {"A": 40.2, "B": 45.5, "C": 50.9, "D": 53.7}
for name, mask in region.items():
    rx, ry, rz = reaction[mask].sum(0)
    print(f"   {name}: vertical {rz:5.1f} kN (paper {published[name]}), horizontal {np.hypot(rx, ry):5.1f} kN")

# viewer: the stones and the fitted network, the scaled published and the best-fit force diagrams side by side,
# every edge coloured by fitted / published force: blue where the fit took force out, red where it added force

def ramp(value):
    """log2 of the ratio, -1 (halved, blue) to +1 (doubled, red), grey at 1."""
    i = 0.5 + 0.5 * np.clip(np.log2(value), -1, 1)
    return Color.from_i(i) if abs(i - 0.5) > 0.05 else Color.grey()

colors = [ramp(value) for value in ratio]

def place(q_, x0):
    """the force diagram for q_ (as in step 1), scaled to the plan width and moved to x0."""
    f_k_i = force.vertex_index()
    pairs = [[f_k_i[a_], f_k_i[b_]] for a_, b_ in force.ordered_edges(form)]
    A = np.zeros((2 * len(edges) + 2, 2 * len(f_k_i)))
    b = np.zeros(2 * len(edges) + 2)
    for row, ((i, j), (u, v), qq) in enumerate(zip(pairs, edges, q_)):
        du, dv = (xy[k_i[v]] - xy[k_i[u]]) * qq
        A[2 * row, 2 * j], A[2 * row, 2 * i], b[2 * row] = 1, -1, du
        A[2 * row + 1, 2 * j + 1], A[2 * row + 1, 2 * i + 1], b[2 * row + 1] = 1, -1, dv
    A[-2, 0] = A[-1, 1] = 1
    solution = np.linalg.lstsq(A, b, rcond=None)[0].reshape(-1, 2)
    dual = force.copy()
    for key, i in f_k_i.items():
        dual.vertex_attributes(key, "xy", [solution[i, 1], -solution[i, 0]])
    return dual

published_dual, fitted_dual = place(scale * q0, 0), place(q, 0)
size = 0.8 * box.ysize / max(published_dual.aabb().ysize, fitted_dual.aabb().ysize)
viewer = Viewer()
group = viewer.scene.add_group(name="stones")
for stone in stones:
    group.add(stone, facecolor=Color.grey().lightened(50), linecolor=Color.grey(), opacity=0.4)
network = viewer.scene.add_group(name="best-fit thrust network")
for (u, v), color in zip(edges, colors):
    network.add(Line(*form.edge_coordinates((u, v))), linecolor=color, linewidth=2)
x0 = box.xmax + 1.5
for name, dual in ((f"published x {scale:.2f}", published_dual), ("best fit", fitted_dual)):
    dual_box = dual.aabb()
    move = Translation.from_vector([x0 - size * dual_box.xmin, box.ymin - size * dual_box.ymin, 0.0])
    dual = dual.transformed(move * Scale.from_factors([size, size, size]))
    group = viewer.scene.add_group(name=name)
    for (a_, b_), color in zip(dual.ordered_edges(form), colors):
        group.add(Line(*dual.edge_coordinates((a_, b_))), linecolor=color)
    group.add(Tag(name, [x0 + 0.3 * size * dual_box.xsize, box.ymin + size * dual_box.ysize + 0.6, 0.0]))
    x0 += size * dual_box.xsize + 1.5
middle = [(box.xmin + x0) / 2, box.ymin + box.ysize / 2, 1.0]
viewer.renderer.camera.target = middle
viewer.renderer.camera.position = [middle[0], middle[1] - 0.8 * (x0 - box.xmin), 0.65 * (x0 - box.xmin)]
viewer.show()
```
