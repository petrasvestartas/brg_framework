Armadillo vault, best fit, tna_armadillo_best_fit.py: the thrust network fitted into the 399 as-built stones of the Armadillo vault (best-fit TNA), compression only, with its force diagram and the support reactions.

Data: as in `mcp_brg_tna_compas_armadillo_as_built_stones`: the published form diagram and force densities (Rippmann et al., AAG 2016, Fig. 5) and the 399 as-built stones of compas_dem (`data/armadillo.obj`, https://github.com/BlockResearchGroup/compas_dem/blob/main/data/armadillo.obj), read into a compas_dem `BlockModel` as in its example https://blockresearchgroup.github.io/compas_dem/latest/examples/dem_armadillo.html.

Steps: the stones become two height fields (intrados, extrados) and a signed distance to their edge in plan on a 5 cm grid. The plan is first corrected to the stones as built: the nodes of the open edges and of the two openings go onto the edge of the stones, 5 cm inside (`EDGE`), and the free nodes follow smoothly. The unknowns are the force densities, q = exp(u), so every edge stays in compression. A damped Gauss-Newton loop, started from the best single scale of the published q, fits the network by the force density method: every node on the middle surface of the stones, a penalty within 10 % of the thickness of the intrados or the extrados (`BAND`), a weak pull to the corrected plan (`PLAN`), so the arches along the open edges stay on the edge stones, a penalty for any node closer than 4 cm to the edge of the stones in plan (`FOOT`, `MARGIN`), the middle of every open-edge edge kept inside the stones too, a penalty for an edge shorter than half its published length (`SHORT`), a pull of every force density to the published one times 0.89 (`REG`), stronger on the edges with a larger published force so the arches along the open edges and the fans at the supports keep their forces, and no horizontal thrust on the internal touchdown, so the force diagram closes around it. Then `vertical_from_q` gives the heights and the reactions, and the force diagram is placed from q, in kN.

Result: 4.0 cm RMS off the middle surface of the stones, 661 of the 664 free nodes inside them, 15 cm on average off the corrected plan, the open edges 4 to 14 cm inside the edge of the stones; form and force edges parallel (0.07 degrees at most over all 1955 edges). Vertical reactions A 43.2, B 61.5, C 56.5, D 61.2 kN (Van Mele et al., IASS 2016: 40.2, 45.5, 50.9, 53.7 kN), horizontal A 31, B 35, C 37, D 0 kN. A smaller `REG` fits the stones closer and moves the forces further from the published ones. The viewer shows, as in RhinoVAULT, the stones in grey, the fitted network as pipes whose section and colour follow the force (pale blue low, through green and yellow, to red high), and its force diagram, closed by the horizontal support reactions, turned half a turn and square to the camera so it reads like Fig. 5b of the paper.

With the published form diagram held fixed the stones cannot be reached; see `mcp_brg_tna_compas_armadillo_best_fit_fixed_form`. The script runs steps 1 and 2 first, so it is one file. Source: https://github.com/petrasvestartas/template_tiling/blob/main/examples/armadillo/03_best_fit_tna.py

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
from scipy.interpolate import LinearNDInterpolator
from scipy.interpolate import NearestNDInterpolator
from scipy.interpolate import RegularGridInterpolator
from scipy.ndimage import distance_transform_edt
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
# Step 3 of the Armadillo vault: the thrust network fitted into the as-built stones (best-fit TNA)
# ==============================================================================

ITERATIONS = 50
PLAN = 0.3  # weight of the pull to the corrected plan, against 1 for height
EDGE = 0.05  # m, the open edges of the network this far inside the edge of the stones
GRID = 0.05  # m, plan grid of the stone sampling
BAND = 20.0  # weight of the penalty for a node outside the stones
FOOT = 20.0  # weight of the penalty for a node beside the stones in plan
MARGIN = 0.04  # m, every node at least this far inside the plan of the stones
REG = 0.1  # weight of the pull of every log q to the published log q

SHORT = 5.0  # weight of the penalty for an edge shorter than half its published length

# 1. the stones as two height fields on a 8 cm plan grid: intrados and extrados, where there is one stone layer
x, y = np.meshgrid(np.arange(V[:, 0].min(), V[:, 0].max(), GRID), np.arange(V[:, 1].min(), V[:, 1].max(), GRID))
grid = np.column_stack([x.ravel(), y.ravel()])
low, high = np.concatenate([np.column_stack(ray(chunk)) for chunk in np.array_split(grid, 150)]).T
ok = np.isfinite(low) & (high - low > 0.02) & (high - low < 0.4)
fields = [(LinearNDInterpolator(grid[ok], values), NearestNDInterpolator(grid[ok], values)) for values in (low[ok], high[ok])]

# the plan of the stones as a signed distance on the same grid: negative over the stones, positive beside them
covered = (np.isfinite(low) & (high > low)).reshape(x.shape)
signed = GRID * (distance_transform_edt(~covered) - distance_transform_edt(covered))
beside = RegularGridInterpolator((y[:, 0], x[0]), signed, bounds_error=False, fill_value=None)

def footprint(xy):
    """distance of plan points to the edge of the stones plus the margin: positive where a node has to move in."""
    return beside(xy[:, ::-1]) + MARGIN

def slope(field, xy, h=0.02):
    """gradient of a plan field by central differences."""
    return (field(xy + [h, 0]) - field(xy - [h, 0])) / (2 * h), (field(xy + [0, h]) - field(xy - [0, h])) / (2 * h)

def stone(xy):
    """intrados and extrados height at plan points, the nearest grid value outside the stones."""
    out = []
    for linear, nearest in fields:
        z = linear(xy)
        z[np.isnan(z)] = nearest(xy[np.isnan(z)])
        out.append(z)
    return out

# 2. force density method on the fixed supports: the free nodes for given q
k_i = form.vertex_index()
edges = list(form.edges_where(_is_edge=True))
C = connectivity_matrix([(k_i[u], k_i[v]) for u, v in edges], "csr")
fixed = [k_i[v] for v in form.vertices_where(is_support=True)]
free = [i for i in range(form.number_of_vertices()) if i not in set(fixed)]
Ci, Cf = C[:, free], C[:, fixed]
X0 = np.array(form.vertices_attributes("xyz"))
for _ in range(30):                                   # supports that sit beside the stones move onto them
    off = np.maximum(footprint(X0[fixed, :2]), 0.0)
    gx, gy = slope(footprint, X0[fixed, :2])
    X0[fixed, :2] -= (off / np.maximum(np.hypot(gx, gy), 1e-9))[:, None] * np.column_stack([gx, gy])

# the plan corrected to the stones: the nodes of the open edges and of the two openings onto the edge of the stones,
# EDGE inside it, the other free nodes carried along (their shift is the average of their neighbours' shifts)
openings = [face for face in form.faces_where(_is_loaded=False) if len(form.face_vertices(face)) > 3]     # 3 arches, 2 openings
rim = {v for face in openings for v in form.face_vertices(face)}
rim = [k_i[v] for v in rim if k_i[v] not in set(fixed)]
inner = [i for i in free if i not in set(rim)]
plan = X0[:, :2].copy()
along = [e for e, (u_, v_) in enumerate(edges) if form.halfedge_face((u_, v_)) in openings or form.halfedge_face((v_, u_)) in openings]
Mid = abs(C[along]) / 2                               # the middles of the edges along the open edges
on_rim = np.zeros(len(X0))
on_rim[rim] = 1.0
for _ in range(100):
    off = footprint(plan[rim]) - MARGIN + EDGE
    gx, gy = slope(footprint, plan[rim])
    plan[rim] -= (off / np.maximum(np.hypot(gx, gy), 1e-9))[:, None] * np.column_stack([gx, gy])
    middle = Mid @ plan                               # an edge is a chord of the curved edge: its middle inside too
    off = np.maximum(footprint(middle) - MARGIN + EDGE, 0.0)
    gx, gy = slope(footprint, middle)
    push = (off / np.maximum(np.hypot(gx, gy), 1e-9))[:, None] * np.column_stack([gx, gy])
    plan -= on_rim[:, None] * (Mid.T @ push)
shift = plan - X0[:, :2]
L = (C.T @ C).tocsr()
shift[inner] = splu(L[inner][:, inner].tocsc()).solve(-(L[inner][:, rim] @ shift[rim]))
plan = X0[:, :2] + shift
length0 = np.linalg.norm(C @ X0[:, :2], axis=1)       # the published edge lengths in plan
pull = np.ones(len(X0))
pull[rim] = 20.0
print(f"3. plan: the {len(rim)} nodes of the open edges were {100 * np.abs(footprint(X0[rim, :2]) - MARGIN + EDGE).mean():.0f} cm (mean, {100 * np.abs(footprint(X0[rim, :2]) - MARGIN + EDGE).max():.0f} cm at most) "
      f"off the edge of the stones in the published plan; corrected plan: inner nodes shifted {100 * np.linalg.norm(shift[inner], axis=1).mean():.0f} cm on average")

P = np.zeros((len(free), 3))
P[:, 2] = load[free]
q0 = np.array(form.edges_attribute("q", keys=edges))

# the touchdown D sits inside the pattern: around it the force diagram closes, so its horizontal reactions sum to zero
box = form.aabb()
center = np.array([box.xmin + box.xsize / 2, box.ymin + box.ysize / 2])
touchdown = np.zeros(len(X0))
touchdown[[i for i in fixed if np.linalg.norm(X0[i, :2] - center) < 3.0]] = 1.0
TD = touchdown @ C.T                                  # per edge: +1 / -1 where it leaves / enters the touchdown

def network(q):
    lu = splu((Ci.T @ diags(q) @ Ci).tocsc())
    return lu.solve(P - Ci.T @ (q[:, None] * (Cf @ X0[fixed]))), lu

def band(X):
    """signed distance of each node outside the stones shrunk by 10 % of their thickness, the mask of those, the middle."""
    zb, zt = stone(X[:, :2])
    below, above = zb + 0.1 * (zt - zb) - X[:, 2], X[:, 2] - zt + 0.1 * (zt - zb)
    return np.where(below > 0, -below, np.maximum(above, 0)), (below > 0) | (above > 0), (zb + zt) / 2

def thrust(q, X):
    """sum of the horizontal reactions of the touchdown."""
    XX = X0.copy()
    XX[free] = X
    return (TD * q) @ (C @ XX[:, :2])

def residual(u):
    q = np.exp(u)
    X, _ = network(q)
    out, _, middle = band(X)
    XX = X0.copy()
    XX[free] = X
    chord, _, _ = band(Mid @ XX)
    short = np.maximum(0.25 - np.sum((C @ XX[:, :2]) ** 2, axis=1) / length0**2, 0.0)
    return np.concatenate([X[:, 2] - middle, BAND * out, BAND * chord, SHORT * short, FOOT * np.maximum(footprint(X[:, :2]), 0.0), FOOT * np.maximum(footprint(Mid @ XX[:, :2]), 0.0), PLAN * (pull[free, None] * (X[:, :2] - plan[free])).ravel(), REG * weight * (u - u0), 10 * thrust(q, X)]), X

def jacobian(u, X):
    q = np.exp(u)
    _, lu = network(q)
    XX = X0.copy()
    XX[free] = X
    dX = [-lu.solve((Ci.T @ diags(C @ XX[:, d])).toarray() * q) for d in range(3)]
    h = 0.02
    gx = (np.sum(stone(X[:, :2] + [h, 0]), 0) - np.sum(stone(X[:, :2] - [h, 0]), 0)) / (4 * h)
    gy = (np.sum(stone(X[:, :2] + [0, h]), 0) - np.sum(stone(X[:, :2] - [0, h]), 0)) / (4 * h)
    dz = dX[2] - gx[:, None] * dX[0] - gy[:, None] * dX[1]
    _, outside, _ = band(X)
    dT = [(TD * q * (C @ XX[:, d])) + (TD * q) @ (Ci @ dX[d]) for d in range(2)]
    fx, fy = slope(footprint, X[:, :2])
    away = (footprint(X[:, :2]) > 0)[:, None]
    M = Mid @ XX
    mx, my = slope(footprint, M[:, :2])
    chord = (footprint(M[:, :2]) > 0)[:, None]
    Mi = Mid[:, free]
    _, off, _ = band(M)                               # the middles of the open-edge edges inside the thickness too
    sx = (np.sum(stone(M[:, :2] + [h, 0]), 0) - np.sum(stone(M[:, :2] - [h, 0]), 0)) / (4 * h)
    sy = (np.sum(stone(M[:, :2] + [0, h]), 0) - np.sum(stone(M[:, :2] - [0, h]), 0)) / (4 * h)
    dm = Mi @ dX[2] - sx[:, None] * (Mi @ dX[0]) - sy[:, None] * (Mi @ dX[1])
    D = C @ XX[:, :2]
    short = (np.sum(D**2, axis=1) < 0.25 * length0**2)[:, None]
    dshort = -2 * short * (D[:, :1] * (Ci @ dX[0]) + D[:, 1:] * (Ci @ dX[1])) / length0[:, None] ** 2
    return np.vstack([dz, BAND * outside[:, None] * dz, BAND * off[:, None] * dm, SHORT * dshort, FOOT * away * (fx[:, None] * dX[0] + fy[:, None] * dX[1]), FOOT * chord * (mx[:, None] * (Mi @ dX[0]) + my[:, None] * (Mi @ dX[1])), PLAN * np.stack([pull[free, None] * dX[0], pull[free, None] * dX[1]], 1).reshape(-1, len(q)), REG * np.diag(weight), 10 * np.array(dT)])

# 3. best fit: the best single scale of the published q first, then damped Gauss-Newton on u = log q
scales = np.logspace(-1, 1, 41)
errors = []
for s in scales:
    X, _ = network(s * q0)
    errors.append(np.sqrt(np.mean((X[:, 2] - band(X)[2]) ** 2)))
scale0 = scales[np.argmin(errors)]
u0 = np.log(np.maximum(scale0 * q0, 1e-4 * np.median(q0)))
u = u0.copy()
published_force = np.exp(u0) * np.linalg.norm(C @ X0[:, :2], axis=1)
weight = np.clip(published_force / np.median(published_force), 0.3, 8.0)   # strong members held hardest
r, X = residual(u)
damping = 1e-2
for _ in range(ITERATIONS):
    J = jacobian(u, X)
    JtJ, g = J.T @ J, J.T @ r
    while damping < 1e8:
        step = np.clip(np.linalg.solve(JtJ + damping * np.diag(np.diag(JtJ) + 1e-9), -g), -1, 1)
        r_new, X_new = residual(u + step)
        if r_new @ r_new < r @ r:
            u, r, X, damping = u + step, r_new, X_new, max(damping / 3, 1e-7)
            break
        damping *= 4
q = np.exp(u)

# 4. the fitted plan into the form diagram, vertical equilibrium with compas_tna, the force diagram placed from q
vertices = list(form.vertices())
for i in fixed:
    form.vertex_attributes(vertices[i], "xy", X0[i, :2].tolist())
for row, i in enumerate(free):
    form.vertex_attributes(vertices[i], "xy", X[row, :2].tolist())
for edge, q_ in zip(edges, q):
    form.edge_attribute(edge, "q", float(q_))
vertical_from_q(form, scale=1.0, density=0.0, kmax=100, tol=1e-6)
xyz = np.array(form.vertices_attributes("xyz"))
zb, zt = ray(xyz[:, :2])
hit = np.isfinite(zb)
hit[fixed] = False
inside = (xyz[:, 2] >= zb) & (xyz[:, 2] <= zt)        # a node beside the stones in plan is not inside
deviation = (xyz[:, 2] - (zb + zt) / 2)[hit]
move = np.linalg.norm(xyz[free, :2] - plan[free], axis=1)
edge = footprint(xyz[rim, :2]) - MARGIN
change = np.abs(np.log(q / np.exp(u0)))
print(f"3. best fit: network - stone middle {100 * np.sqrt(np.mean(deviation**2)):.1f} cm rms, "
      f"{inside[free].sum()} of {len(free)} nodes inside the stones, {100 * move.mean():.0f} cm mean ({100 * move.max():.0f} cm max) off the corrected plan, open edges {-100 * edge.mean():.0f} cm (mean, {-100 * edge.max():.0f} - {-100 * edge.min():.0f} cm) inside the edge of the stones, "
      f"force densities off the published x {scale0:.2f} by {100 * (np.exp(np.median(change)) - 1):.0f} % median")

f_k_i = force.vertex_index()
force_edges = [[f_k_i[a], f_k_i[b]] for a, b in force.ordered_edges(form)]
xy = xyz[:, :2]
A = np.zeros((2 * len(edges) + 2, 2 * len(f_k_i)))
b = np.zeros(2 * len(edges) + 2)
for row, ((i, j), (u_, v_), q_) in enumerate(zip(force_edges, edges, q)):
    du, dv = (xy[k_i[v_]] - xy[k_i[u_]]) * q_
    A[2 * row, 2 * j], A[2 * row, 2 * i], b[2 * row] = 1, -1, du
    A[2 * row + 1, 2 * j + 1], A[2 * row + 1, 2 * i + 1], b[2 * row + 1] = 1, -1, dv
A[-2, 0] = A[-1, 1] = 1
solution = np.linalg.lstsq(A, b, rcond=None)[0].reshape(-1, 2)
for key, i in f_k_i.items():
    force.vertex_attributes(key, "xy", [solution[i, 1], -solution[i, 0]])
force.attributes["scale"] = 1.0
form_vectors = np.array([xy[k_i[v_]] - xy[k_i[u_]] for u_, v_ in edges])
force_vectors = solution[[j for _, j in force_edges]] - solution[[i for i, _ in force_edges]]
cosine = np.abs(np.einsum("ij,ij->i", form_vectors, force_vectors)) / np.linalg.norm(form_vectors, axis=1) / np.linalg.norm(force_vectors, axis=1)
angle = np.degrees(np.arccos(np.clip(cosine, 0, 1)))
carrying = np.linalg.norm(force_vectors, axis=1) > 0.01 * np.linalg.norm(force_vectors, axis=1).max()
print(f"   force diagram: {len(force_edges)} edges, largest angle to their form edge {angle.max():.2f} deg over all edges, "
      f"{angle[carrying].max():.2f} deg over the {carrying.sum()} edges above 1 % of the largest force")

# equilibrium: at every free node the edge forces q (xi - xj) and the load sum to zero; and the edges along the open
# edges sampled at eleven points against the stones, by vertical rays
out_of_balance = np.asarray(C.T @ (q[:, None] * (C @ xyz)))[free] - P
samples = np.array([xyz[k_i[u_]] + t * (xyz[k_i[v_]] - xyz[k_i[u_]]) for u_, v_ in (edges[e] for e in along) for t in np.linspace(0, 1, 11)])
zb, zt = ray(samples[:, :2])
print(f"   equilibrium: largest out-of-balance force at a free node {np.abs(out_of_balance[:, :2]).max():.0e} kN horizontal, {np.abs(out_of_balance[:, 2]).max():.0e} kN vertical")
print(f"   open edges: {len(along)} edges sampled at {len(samples)} points, {(~np.isfinite(zb)).sum()} beside the stones in plan, "
      f"{((samples[:, 2] < zb) | (samples[:, 2] > zt)).sum()} under the intrados or over the extrados (at most {100 * np.nanmax(np.maximum(zb - samples[:, 2], samples[:, 2] - zt)):.0f} cm); "
      f"shortest edge {np.min(np.linalg.norm(C @ xyz[:, :2], axis=1) / length0):.2f} of its published length")

# 5. reactions per support (Van Mele et al. 2016): A the leg, D the internal touchdown, B and C the linear supports
supports = list(form.vertices_where(is_support=True))
S = np.array(form.vertices_attributes("xy", keys=supports))
reaction = -np.array(form.vertices_attributes(["_rx", "_ry", "_rz"], keys=supports))
box = form.aabb()
inner = np.linalg.norm(S - center, axis=1) < 3.0      # the touchdown sits inside, the three others on the rim
leg = ~inner & (S[:, 1] > center[1])                  # the leg points to +y in the frame of the stones
groups = {"A": leg, "B": ~inner & ~leg & (S[:, 0] > center[0]), "C": ~inner & ~leg & (S[:, 0] < center[0]), "D": inner}
published = {"A": 40.2, "B": 45.5, "C": 50.9, "D": 53.7}
print(f"   self-weight {load.sum():.1f} kN, vertical reactions {reaction[:, 2].sum():.1f} kN")
for name, group in groups.items():
    rx, ry, rz = reaction[group].sum(0)
    print(f"   {name}: {group.sum():2d} supports, vertical {rz:5.1f} kN (paper {published[name]}), horizontal {np.hypot(rx, ry):5.1f} kN")

# viewer: as RhinoVAULT shows it: the stones in grey, the fitted network as pipes, radius and colour by force, and the
# force diagram beside it, closed by the support reactions, turned half a turn and tilted to the camera so it reads
# like Fig. 5b

STOPS = [(0.0, (0.60, 0.76, 0.92)), (0.25, (0.40, 0.75, 0.85)), (0.45, (0.58, 0.82, 0.18)), (0.65, (0.95, 0.85, 0.08)), (0.85, (0.96, 0.50, 0.10)), (1.0, (0.90, 0.10, 0.15))]

def rhinovault(i):
    """RhinoVAULT force colours: pale blue for the lowest force, through green and yellow to red for the highest."""
    i = float(np.clip(i, 0.0, 1.0))
    for (a, ca), (b, cb) in zip(STOPS, STOPS[1:]):
        if i <= b:
            return Color(*(np.array(ca) + (i - a) / (b - a) * (np.array(cb) - np.array(ca))))

def pipes(lines, radii, sides=10):
    """one mesh of pipes, a cylinder of its own radius around every line."""
    vertices, faces = [], []
    angle = np.linspace(0, 2 * np.pi, sides, endpoint=False)
    for (a, b), r in zip(lines, radii):
        a, b = np.array(a), np.array(b)
        w = (b - a) / np.linalg.norm(b - a)
        u = np.cross(w, [0, 0, 1] if abs(w[2]) < 0.9 else [1, 0, 0])
        u /= np.linalg.norm(u)
        ring = r * (np.outer(np.cos(angle), u) + np.outer(np.sin(angle), np.cross(w, u)))
        n = len(vertices)
        vertices += (a + ring).tolist() + (b + ring).tolist()
        faces += [[n + i, n + (i + 1) % sides, n + sides + (i + 1) % sides, n + sides + i] for i in range(sides)]
        faces += [list(range(n + sides - 1, n - 1, -1)), list(range(n + sides, n + 2 * sides))]
    return Mesh.from_vertices_and_faces(vertices, faces)

force_edges = list(force.ordered_edges(form))
forces = np.array([force.edge_length(edge) for edge in force_edges])
level = np.sqrt(np.minimum(forces / np.percentile(forces, 99.5), 1.0))      # pipe section proportional to force
LEVELS = 16
band = np.minimum((level * LEVELS).astype(int), LEVELS - 1)

# the horizontal reaction of every support closes its force polygon: the outer edges of the force diagram
fixed_ = set(form.vertices_where(is_support=True))
reactions = []
for v in fixed_:
    ends = []
    for n in form.vertex_neighbors(v):
        if n in fixed_ and not form.edge_attribute((v, n), "_is_edge"):
            ends += [f for f in (form.halfedge_face((v, n)), form.halfedge_face((n, v))) if f is not None and force.has_vertex(f)]
    if len(ends) == 2:
        reactions.append(ends)

dual = force.transformed(Rotation.from_axis_and_angle([0, 0, 1], np.pi))
force_box = dual.aabb()
size = max(box.xsize, box.ysize) / max(force_box.xsize, force_box.ysize)
to_side = Translation.from_vector([box.xmax + 1.5 - size * force_box.xmin, box.ymin - size * force_box.ymin, 0.0])
tilt = Rotation.from_axis_and_angle([1, 0, 0], np.arctan2(0.95, 0.75), point=[0, box.ymin, 0])    # square to the camera
dual.transform(tilt * to_side * Scale.from_factors([size, size, size]))

viewer = Viewer()
width = box.xsize + 1.5 + dual.aabb().xsize            # the vault and the force diagram side by side
middle = [box.xmin + width / 2, box.ymin + box.ysize / 2, 1.0]
viewer.renderer.camera.target = middle
viewer.renderer.camera.position = [middle[0], middle[1] - 0.95 * width, 0.75 * width]
group = viewer.scene.add_group(name="stones")
for stone_ in stones:
    group.add(stone_, facecolor=Color.grey().lightened(60), linecolor=Color.grey().lightened(20), opacity=0.35)
network = viewer.scene.add_group(name="thrust network")
diagram = viewer.scene.add_group(name="force diagram")
for n in range(LEVELS):
    color = rhinovault((n + 0.5) / LEVELS)
    members = [(edge, force_edge, i) for edge, force_edge, i, b in zip(edges, force_edges, level, band) if b == n]
    if members:
        network.add(pipes([form.edge_coordinates(edge) for edge, _, _ in members], [max(0.010, 0.05 * i) for _, _, i in members]), facecolor=color, show_lines=False)
    for _, force_edge, _ in members:
        diagram.add(Line(*dual.edge_coordinates(force_edge)), linecolor=color.darkened(15), linewidth=2)
for a, b in reactions:
    length = np.linalg.norm(np.array(force.vertex_coordinates(a)) - np.array(force.vertex_coordinates(b)))
    color = rhinovault(np.sqrt(min(length / np.percentile(forces, 99.5), 1.0)))
    diagram.add(Line(dual.vertex_coordinates(a), dual.vertex_coordinates(b)), linecolor=color.darkened(15), linewidth=2)
viewer.show()
```
