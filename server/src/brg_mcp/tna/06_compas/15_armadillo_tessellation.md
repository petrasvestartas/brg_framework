Armadillo vault, tessellation, tna_armadillo_tessellation.py: the best-fit thrust surface of the Armadillo vault cut into staggered voussoirs whose bed joints cross the force flow, next to the 399 stones as built.

Rules from Rippmann et al., AAG 2016, section 3.2, and Rippmann and Block, "Computational Tessellation of Freeform, Cut-Stone Vaults", Nexus Network Journal 2018: courses whose bed joints cross the force flow, course height 80 cm at the supports to 40 cm at the top, voussoirs 50 cm long, a staggered bond, and the thickness of the stones as built offset to both sides of the thrust surface.

Steps: the network of `mcp_brg_tna_compas_armadillo_best_fit` becomes a triangle surface, refined until no edge is longer than 6 cm (`MESH`), the longest edges first, and laid onto the Loop subdivision of the network (`LOOP` = 4), so the middle surface is smooth as in AAG 2016 §3.1 ("after subdivision and smoothing") rather than the network's flat faces with their folds; a triangle the fit left turned over is put right first. With `FIELD` "lines" (default) the pattern is given as drawn lines (`armadillo_joint_lines.json` in template_tiling): 69 course lines, each a polyline on the middle surface with a point where a head joint meets it, and 331 head joints, each one straight line; no outline of a stone or of the vault. Every drawn point goes onto the thrust surface, every segment is walked from triangle to triangle straight to its end, a line that ends free runs on to the edge of the surface (`REACH`), the edges crossed are joints, and the triangles that hang together between joints are one voussoir; the vertices of the joints then move onto the drawn lines. `JOINTS` False cuts along the course lines alone, the course stripes of DETAIL 2016, Fig. 10b. `FIELD` "patches" takes the course lines from a rough global subdivision instead (`armadillo_course_patches.json`): 30 lines, each given by a few points (132 in all) and drawn as the geodesics on the thrust surface from point to point: 15 that bound 11 strips of the vault (one from each support, the leg in two, two along each arm between an opening and the edge) and 15 at the centre, round the three singular points, which keep their corners. Many are one geodesic between their two end points (the lines across the arms and the leg are geodesics to 1 - 2 cm). Inside a strip a course line is a blend of the strip's two ends: the points where the heat-method distance on the surface to the first (a support or a line) is a given share of the sum of the distances to both, so it is an offset of the support next to a support. Every course line outside the centre is then smoothed into a cubic spline with a knot every 1.5 m (`KNOTS`), as in the course drawing of AAG 2016, Fig. 6b. The head joints of the drawn lines then end on these course lines (`SNAP`). `FIELD` "built" gives every triangle the stone above it instead. The other modes generate courses as stripes of one field phi, as for the MADA courses: the heat-method geodesic distance to the supports (potpourri3d), turned square to the free edges within 0.6 m, divided by the course height (70 cm at the supports to 40 cm at the top) and integrated by least squares; "guides" pins phi to a few course lines given as plain input (`armadillo_guide_curves.json`), "edges" uses the rules alone, "force" follows the principal compression. There each triangle goes to its course and to a head-joint interval, and the joints are staggered and smoothed. The voussoirs are closed into blocks with the thickness of the stones.

Result: 399 voussoirs, one under every stone as built, 13 to 122 kg (as built 18 to 124 kg, 5 to 95 %). Measured centimetre by centimetre against the middle outlines of the stones, the joints lie 0.4 cm from them on average, all within 5 cm and 99 % within 2 cm (the stones stand 1 to 3 cm apart). With `FIELD` "patches" (28 given lines through 93 points, and per strip only a course count and one grading factor), 39 of the 69 course lines are generated, 3.3 cm from the built ones on average and 97 % of their length within 10 cm, and the 392 voussoirs have their joints 2.1 cm from the stones' on average, 91 % within 5 cm (measured on the thrust surface); at each of the three singular points the courses meet in one point, as in AAG 2016 Fig. 6b. Rules do not give this pattern: with the course lines as built, head joints set evenly along each course come within 10 cm of the built ones for 58 %; generated courses bring 73 % of the bed joints within 10 cm with five guide lines and 57 % with the rules alone. The voussoirs are also one polygon mesh of closed tiles (`tiles`): a face per voussoir, corners where joints meet (T-junctions included, so neighbours share every edge), the edge of the vault kept curved. The viewer shows the drawn course lines, the voussoirs, the stones as built and the tile mesh.

The script runs steps 1 to 3 first, so it is one file; it takes about three minutes and needs `potpourri3d`. Source: https://github.com/petrasvestartas/template_tiling/blob/main/examples/armadillo/04_tessellation.py

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_dem 0.6.0`, `compas_viewer 2.0.2`, `scipy 1.18.1`, `potpourri3d 1.4.0`.

```python
import json
import numpy as np
import potpourri3d as pp3d
from compas.colors import Color
from compas.datastructures import Mesh
from compas.files import OBJ
from compas.geometry import Polyline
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
from scipy.interpolate import LinearNDInterpolator
from scipy.interpolate import make_lsq_spline
from scipy.interpolate import NearestNDInterpolator
from scipy.interpolate import RegularGridInterpolator
from scipy.ndimage import distance_transform_edt
from scipy.sparse import coo_matrix
from scipy.sparse import diags
from scipy.sparse import vstack as sparse_vstack
from scipy.sparse.csgraph import connected_components
from scipy.sparse.linalg import factorized
from scipy.sparse.linalg import splu
from scipy.sparse.linalg import spsolve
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
PLAN = 0.3                                            # weight of the pull to the corrected plan, against 1 for height
EDGE = 0.05                                           # m, the open edges of the network this far inside the edge of the stones
GRID = 0.05                                           # m, plan grid of the stone sampling
BAND = 20.0                    # weight of the penalty for a node outside the stones
FOOT = 20.0                                           # weight of the penalty for a node beside the stones in plan
MARGIN = 0.04                                         # m, every node at least this far inside the plan of the stones
REG = 0.1                       # weight of the pull of every log q to the published log q

SHORT = 5.0                  # weight of the penalty for an edge shorter than half its published length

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

# ==============================================================================
# Step 4 of the Armadillo vault: the thrust surface of step 3 cut into voussoirs, and compared with the 399 stones
# ==============================================================================

HEIGHT = 0.70, 0.40                                   # course height at the supports and at the top, m
WIDTH = 0.50                                          # voussoir length along a course, m
MESH = 0.06                                           # m, longest edge of the triangles the thrust surface is refined into
LOOP = 4                                              # Loop subdivisions of the network for the smooth middle surface (0: the network in flat triangles)
FIELD = "lines"                                       # "lines" (drawn joint lines), "patches" (strips between a few lines), "guides", "built" (the stones), "edges", "distance", "force" (rules)
LINES = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/armadillo/armadillo_joint_lines.json"  # FIELD = "lines"; the head joints of "patches"
PATCHES = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/armadillo/armadillo_course_patches.json"  # FIELD = "patches"
KNOTS = 1.5                                           # m, FIELD = "patches": every course line is smoothed on the surface into a cubic spline with a knot this often
SNAP = 0.15                                           # m, FIELD = "patches": a line that ends this close to a course line ends on it
RIM_STEP = 0.12                                       # m, the tiles keep a point this often along the edge of the vault
JOINTS = True                                         # False: the course lines alone, without the head joints (the course stripes)
REACH = 0.25                                          # m, a drawn line that ends free is carried on this far, across the edge
GUIDES = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/armadillo/armadillo_guide_curves.json"  # FIELD = "guides"
FREE_EDGE = 0.6                                            # m, band along the free edges where the courses turn square to them
FIT = 50.0                                            # 1/m2, pull of phi to the courses of the stones as built (FIELD = "built")
WEIGHT = 1.0                                          # 0 - 1, courses lower where the stones are thicker (1: equal weight)
SPREAD = 0.15                                         # m, smoothing length of the distance gradient
SMOOTH = 3                                            # averaging passes of the force tensors over the network
STAGGER = 200                                         # iterations of the bond optimisation
DENSITY = 2320                                        # kg/m3 (Van Mele et al., IASS 2016)

# 1. the thrust surface: the faces of the network as triangles, the force of every edge as a membrane tensor
k_i = form.vertex_index()
V = np.array(form.vertices_attributes("xyz"))
support = np.array([bool(form.vertex_attribute(v, "is_support")) for v in form.vertices()])
F = []
for face in form.faces():
    loop = [k_i[v] for v in form.face_vertices(face)]
    if not form.face_attribute(face, "_is_loaded") and len(loop) > 3:
        continue                                      # the two openings; the unloaded triangles fill the leg's foot
    F += [[loop[0], loop[i], loop[i + 1]] for i in range(1, len(loop) - 1)]
F = np.array(F)
N = np.zeros((len(V), 3, 3))                          # sum of q (x_j - x_i)(x_j - x_i)^T / 2 at both ends of an edge
for u, v in form.edges_where(_is_edge=True):
    i, j = k_i[u], k_i[v]
    d = V[j] - V[i]
    N[[i, j]] += 0.5 * form.edge_attribute((u, v), "q") * np.outer(d, d)
for _ in range(SMOOTH):                               # the triangulated diagram zig-zags: average over neighbours
    N = 0.5 * N + 0.5 * np.array([N[[k_i[n] for n in form.vertex_neighbors(v)]].mean(0) for v in form.vertices()])

# the fit of step 3 leaves a triangle or two turned over (a node pulled across the edge opposite, at the foot of a
# support): the nodes of such a triangle move to the middle of their neighbours until it lies the right way up again
around = [set() for _ in V]
for i, j, k in F:
    around[i] |= {j, k}; around[j] |= {i, k}; around[k] |= {i, j}
pairs = {}
for t, f_ in enumerate(F):
    for k in range(3):
        pairs.setdefault((min(f_[k], f_[(k + 1) % 3]), max(f_[k], f_[(k + 1) % 3])), []).append(t)
on_edge = np.zeros(len(V), bool)
on_edge[[i for key, t in pairs.items() if len(t) == 1 for i in key]] = True
pairs = np.array([t for t in pairs.values() if len(t) == 2])
for turned_over in range(10):
    normal = np.cross(V[F[:, 1]] - V[F[:, 0]], V[F[:, 2]] - V[F[:, 0]])
    normal /= np.linalg.norm(normal, axis=1)[:, None] + 1e-12
    against = np.einsum("ij,ij->i", normal[pairs[:, 0]], normal[pairs[:, 1]]) < -0.5
    size = np.linalg.norm(np.cross(V[F[:, 1]] - V[F[:, 0]], V[F[:, 2]] - V[F[:, 0]]), axis=1)
    turned = np.unique(np.where(size[pairs[against, 0]] < size[pairs[against, 1]], pairs[against, 0], pairs[against, 1]))  # the smaller one
    if not len(turned):
        break
    for i in set(F[turned].ravel()):
        if not on_edge[i] and not support[i]:
            V[i] = V[list(around[i])].mean(0)

network_V, network_F, network_support = V.copy(), F.copy(), support.copy()
def refine(V, F, N, support, longest):
    """split every edge longer than `longest` at its midpoint (the tensors averaged, a midpoint between supports a
    support) and every triangle along with its split edges, into two, three or four."""
    E = np.sort(np.vstack([F[:, [0, 1]], F[:, [1, 2]], F[:, [2, 0]]]), axis=1)
    E, index = np.unique(E, axis=0, return_inverse=True)
    split = np.linalg.norm(V[E[:, 0]] - V[E[:, 1]], axis=1) > longest
    middle = np.full(len(E), -1)
    middle[split] = len(V) + np.arange(split.sum())
    m = middle[index.reshape(3, -1).T]                 # per triangle: the midpoints of ab, bc, ca, or -1
    count = (m >= 0).sum(1)
    out = [F[count == 0]]
    a, b, c = F[count == 3].T
    ab, bc, ca = m[count == 3].T
    out += [np.column_stack(t) for t in ([a, ab, ca], [ab, b, bc], [ca, bc, c], [ab, bc, ca])]
    for k in range(3):                                # turned so that the edge that differs from the other two comes first
        turn = [k, (k + 1) % 3, (k + 2) % 3]
        one = (count == 1) & (m[:, k] >= 0)
        a, b, c = F[one][:, turn].T
        ab = m[one, k]
        out += [np.column_stack(t) for t in ([a, ab, c], [ab, b, c])]
        two = (count == 2) & (m[:, k] < 0)
        a, b, c = F[two][:, turn].T                   # ab is whole, bc and ca are split
        bc, ca = m[two, (k + 1) % 3], m[two, (k + 2) % 3]
        out += [np.column_stack(t) for t in ([c, ca, bc], [a, b, bc], [a, bc, ca])]
    V = np.vstack([V, V[E[split]].mean(1)])
    N = np.concatenate([N, N[E[split]].mean(1)])
    support = np.concatenate([support, support[E[split]].all(1)])
    return V, np.vstack(out), N, support, split.sum()

# the longest edges first, so that the long thin triangles of the fans at the supports end up as well shaped as the rest
longest = 2.0
while True:
    V, F, N, support, split = refine(V, F, N, support, longest)
    if not split:
        if longest == MESH:
            break
        longest = max(MESH, longest / np.sqrt(2))


def loop_subdivision(V, F, fixed, levels):
    """Loop subdivision of a triangle mesh: a smooth surface through the network, as the 'subdivision and smoothing'
    of the middle surface in AAG 2016 (section 3.1). The free edges follow the cubic B-spline of their polygon; the
    support vertices, and the edges between two of them on the boundary, stay where they are."""
    for _ in range(levels):
        E = np.sort(np.vstack([F[:, [0, 1]], F[:, [1, 2]], F[:, [2, 0]]]), axis=1)
        E, index, count = np.unique(E, axis=0, return_inverse=True, return_counts=True)
        index = index.reshape(3, -1).T
        free = count == 1
        opposite = np.full((len(E), 2), -1)
        for t, corner in enumerate(F):
            for k in range(3):
                slot = 0 if opposite[index[t, k], 0] < 0 else 1
                opposite[index[t, k], slot] = corner[(k + 2) % 3]
        edge_points = 0.5 * (V[E[:, 0]] + V[E[:, 1]])
        inner = ~free & (opposite[:, 1] >= 0)
        edge_points[inner] = 0.375 * (V[E[inner, 0]] + V[E[inner, 1]]) + 0.125 * (V[opposite[inner, 0]] + V[opposite[inner, 1]])
        n = np.bincount(E.ravel(), minlength=len(V))
        around = np.zeros_like(V)
        np.add.at(around, E[:, 0], V[E[:, 1]])
        np.add.at(around, E[:, 1], V[E[:, 0]])
        beta = (0.625 - (0.375 + 0.25 * np.cos(2 * np.pi / np.maximum(n, 3))) ** 2) / np.maximum(n, 3)
        points = (1 - n * beta)[:, None] * V + beta[:, None] * around
        on_rim = np.zeros(len(V), bool)
        on_rim[E[free].ravel()] = True
        rim_n = np.bincount(E[free].ravel(), minlength=len(V))
        rim_around = np.zeros_like(V)
        np.add.at(rim_around, E[free, 0], V[E[free, 1]])
        np.add.at(rim_around, E[free, 1], V[E[free, 0]])
        points[on_rim] = np.where((rim_n[on_rim] == 2)[:, None], 0.75 * V[on_rim] + 0.125 * rim_around[on_rim], V[on_rim])
        points[fixed] = V[fixed]
        middle = len(V) + np.arange(len(E))
        a, b, c = F.T
        ab, bc, ca = middle[index[:, 0]], middle[index[:, 1]], middle[index[:, 2]]
        F = np.vstack([np.column_stack(t) for t in ([a, ab, ca], [ab, b, bc], [ca, bc, c], [ab, bc, ca])])
        fixed = np.concatenate([fixed, fixed[E].all(1) & free])
        V = np.vstack([points, edge_points])
    return V, F


def closest_points(P, V, F):
    """the closest point of the triangles V[F] to every point of P"""
    near = cKDTree(V[F].mean(1)).query(P, k=12)[1]
    a, b, c = V[F[near, 0]], V[F[near, 1]], V[F[near, 2]]
    p = P[:, None, :]
    ab, ac = b - a, c - a
    normal = np.cross(ab, ac)
    normal /= np.linalg.norm(normal, axis=-1)[..., None] + 1e-15
    q = p - np.einsum("ijk,ijk->ij", p - a, normal)[..., None] * normal
    inside = np.ones(near.shape, bool)
    for u, v in ((a, b), (b, c), (c, a)):              # the plane point is inside if it lies left of all three sides
        inside &= np.einsum("ijk,ijk->ij", np.cross(v - u, q - u), normal) >= 0
    best = np.where(inside[..., None], q, np.inf)
    for u, v in ((a, b), (b, c), (c, a)):              # or the closest point of a side
        s_ = np.clip(np.einsum("ijk,ijk->ij", p - u, v - u) / np.maximum(np.einsum("ijk,ijk->ij", v - u, v - u), 1e-15), 0, 1)
        side = u + s_[..., None] * (v - u)
        closer = np.linalg.norm(side - p, axis=-1) < np.linalg.norm(best - p, axis=-1)
        best[closer] = side[closer]
    pick = np.argmin(np.linalg.norm(best - p, axis=-1), axis=1)
    return best[np.arange(len(P)), pick]


# the refined triangles are flat pieces of the network's faces (its folds stay sharp, 91 % of the edge length lies flat):
# every vertex goes onto the smooth surface of the network's Loop subdivision, the supports stay where they are
if LOOP:
    smooth_V, smooth_F = loop_subdivision(network_V, network_F, network_support.copy(), LOOP)
    E = np.sort(np.vstack([smooth_F[:, [0, 1]], smooth_F[:, [1, 2]], smooth_F[:, [2, 0]]]), axis=1)
    E, count = np.unique(E, axis=0, return_counts=True)
    smooth_rim = E[count == 1]                         # the rim of the smooth surface: the B-splines of the free edges
    E = np.sort(np.vstack([F[:, [0, 1]], F[:, [1, 2]], F[:, [2, 0]]]), axis=1)
    E, count = np.unique(E, axis=0, return_counts=True)
    rim = np.zeros(len(V), bool)
    rim[E[count == 1].ravel()] = True
    inner = ~support & ~rim
    V[inner] = closest_points(V[inner], smooth_V, smooth_F)
    # a vertex on a free edge goes onto the rim of the smooth surface (along an opening the polygon of the network lies
    # on the smooth surface, which reaches past it into the opening, so its closest point would stay on the polygon)
    free = rim & ~support
    a, b = smooth_V[smooth_rim[:, 0]], smooth_V[smooth_rim[:, 1]]
    near = cKDTree(0.5 * (a + b)).query(V[free], k=16)[1]
    s_ = np.clip(np.einsum("ijk,ijk->ij", V[free][:, None] - a[near], b[near] - a[near]) / np.maximum(np.einsum("ijk,ijk->ij", b[near] - a[near], b[near] - a[near]), 1e-15), 0, 1)
    on = a[near] + s_[..., None] * (b[near] - a[near])
    V[free] = on[np.arange(len(near)), np.argmin(np.linalg.norm(on - V[free][:, None], axis=-1), axis=1)]
A, B, C = V[F[:, 0]], V[F[:, 1]], V[F[:, 2]]
normal = np.cross(B - A, C - A)
area = np.linalg.norm(normal, axis=1) / 2
normal /= 2 * area[:, None]
vertex_normal = np.zeros_like(V)
for k in range(3):
    np.add.at(vertex_normal, F[:, k], normal * area[:, None])
vertex_normal /= np.linalg.norm(vertex_normal, axis=1)[:, None] + 1e-12
print(f"4. thrust surface: {len(V)} vertices, {len(F)} triangles, {area.sum():.1f} m2")

# 2. the force flow per triangle: principal compression direction in the tangent plane and its anisotropy m (0 - 1)
T = N[F].mean(1)
P = np.eye(3)[None] - normal[:, :, None] * normal[:, None, :]
T = P @ T @ P
values, vectors = np.linalg.eigh(T)
flow = vectors[:, :, 2]
anisotropy = np.clip((values[:, 2] - values[:, 1]) / (values[:, 2] + values[:, 1] + 1e-12), 0, 1)

# the gradient operator of a piecewise linear field on the triangles: grad = sum phi_i (n x e_i) / 2A
rows, cols, data = [], [], []
for k in range(3):
    e = V[F[:, (k + 2) % 3]] - V[F[:, (k + 1) % 3]]
    g = np.cross(normal, e) / (2 * area[:, None])
    for d in range(3):
        rows.append(3 * np.arange(len(F)) + d)
        cols.append(F[:, k])
        data.append(g[:, d])
G = coo_matrix((np.concatenate(data), (np.concatenate(rows), np.concatenate(cols))), shape=(3 * len(F), len(V))).tocsr()

# 3. the distance to the supports on the surface: the heat method (Crane, Weischedel and Wardetzky 2013, geometry-central
# through potpourri3d), as for the MADA courses in tools/tiling/mada/signed_distance.py; its gradient, smoothed by a
# short vector diffusion (mass + l^2 cotan Laplacian) and set to unit length, points away from the nearest support
geodesic = pp3d.MeshHeatMethodDistanceSolver(V, F).compute_distance_multisource(np.flatnonzero(support))
mass = pp3d.vertex_areas(V, F)
diffuse = factorized((diags(mass) + SPREAD**2 * pp3d.cotan_laplacian(V, F)).tocsc())
raw = (G @ geodesic).reshape(-1, 3)
at_vertex = np.zeros_like(V)
for k in range(3):
    np.add.at(at_vertex, F[:, k], raw * area[:, None] / 3)
at_vertex = np.column_stack([diffuse(at_vertex[:, d]) for d in range(3)])
away = at_vertex[F].mean(1)
away -= np.einsum("ij,ij->i", away, normal)[:, None] * normal
away /= np.linalg.norm(away, axis=1)[:, None] + 1e-12
flow *= np.sign(np.einsum("ij,ij->i", flow, away))[:, None] + (np.einsum("ij,ij->i", flow, away) == 0)[:, None]

# the free edges (the edge arches and the openings): the force runs along them, so a course must meet them square.
# Near a free edge (a band of FREE_EDGE metres, from a second heat-method distance) the distance gradient is turned along it.
edge_count = {}
for f_ in F:
    for k in range(3):
        key = (min(f_[k], f_[(k + 1) % 3]), max(f_[k], f_[(k + 1) % 3]))
        edge_count[key] = edge_count.get(key, 0) + 1
rim = np.zeros(len(V), bool)
rim[[i for key, c in edge_count.items() if c == 1 for i in key]] = True
to_edge = pp3d.MeshHeatMethodDistanceSolver(V, F).compute_distance_multisource(np.flatnonzero(rim & ~support))
across = (G @ to_edge).reshape(-1, 3)
across -= np.einsum("ij,ij->i", across, normal)[:, None] * normal
across /= np.linalg.norm(across, axis=1)[:, None] + 1e-12
along_edge = away - np.einsum("ij,ij->i", away, across)[:, None] * across
along_edge /= np.linalg.norm(along_edge, axis=1)[:, None] + 1e-12
edge_weight = np.exp(-((to_edge[F].mean(1) / FREE_EDGE) ** 2))

# phi, the course number: 0 on the supports, one course per course height. With FIELD = "distance" (the striping of the
# built vault, DETAIL 2016 Fig. 10b) the courses are offsets of the supports: phi is the geodesic distance counted in
# course heights, h = 80 cm at a support shrinking linearly to 40 cm at the farthest point (the top), so
# phi = integral of 1 / h. With FIELD = "force" phi is fitted by least squares (a Poisson equation) to the principal
# compression of the network over h where it has a clear direction, to the distance gradient elsewhere.
centroid = (A + B + C) / 3
farthest = geodesic.max()
if FIELD == "force":
    direction = anisotropy[:, None] * flow + (1 - anisotropy[:, None]) * away
else:
    direction = (1 - edge_weight[:, None]) * away + edge_weight[:, None] * along_edge
direction /= np.linalg.norm(direction, axis=1)[:, None] + 1e-12
if FIELD in ("force", "edges", "built", "guides", "lines", "patches"):
    level = np.clip(geodesic[F].mean(1) / farthest, 0, 1)
    height = HEIGHT[0] + (HEIGHT[1] - HEIGHT[0]) * level
    zb_, zt_ = stone(((A + B + C) / 3)[:, :2])
    thick = np.clip((zt_ - zb_) * np.abs(normal[:, 2]), 0.04, 0.4)
    height = height * (np.median(thick) / thick) ** WEIGHT
    W = diags(np.repeat(area, 3))
    L = (G.T @ W @ G).tocsr()
    rhs = G.T @ W @ (direction / height[:, None]).ravel()
    if FIELD == "built":
        # the courses of the stones as built, read automatically: every stone's extrados outline; two stones that share
        # a joint across the force lie in neighbouring courses (the one farther from the supports one higher), along
        # the force in the same course; the course numbers follow by least squares from the stones on the supports (0)
        centre_of = cKDTree(centroid)
        loops, middles, owners = [], [], []
        for i_, s_ in enumerate(stones):
            _, t_ = centre_of.query(np.array(s_.centroid()))
            face = max(s_.faces(), key=lambda f: np.dot(s_.face_normal(f), normal[t_]) * (s_.face_area(f) > 0.02))
            loop = np.array(s_.face_coordinates(face))
            loops.append(loop)
            middles += list(0.5 * (loop + np.roll(loop, -1, 0)))
            owners += [i_] * len(loop)
        middles, owners = np.array(middles), np.array(owners)
        sides = np.vstack([np.roll(l_, -1, 0) - l_ for l_ in loops])
        _, t_ = centre_of.query(middles)
        is_bed = np.abs(np.einsum("ij,ij->i", sides, direction[t_])) < np.cos(np.radians(45)) * np.linalg.norm(sides, axis=1)
        far = geodesic[cKDTree(V).query([l_.mean(0) for l_ in loops])[1]]
        rows, value = [], []
        for a_, b_ in cKDTree(middles).query_pairs(0.06):
            i_, j_ = owners[a_], owners[b_]
            if i_ == j_:
                continue
            bed = is_bed[a_] and is_bed[b_]
            if bed:
                i_, j_ = (i_, j_) if far[i_] < far[j_] else (j_, i_)
            rows.append((i_, j_)); value.append(1.0 if bed else 0.0)
        rows, value = np.array(rows), np.array(value)
        on_support = np.array([cKDTree(V[support]).query(l_)[0].min() < 0.10 for l_ in loops])
        n_ = len(loops)
        D_ = coo_matrix((np.concatenate([-np.ones(len(rows)), np.ones(len(rows))]),
                         (np.tile(np.arange(len(rows)), 2), np.concatenate([rows[:, 0], rows[:, 1]]))), shape=(len(rows), n_)).tocsr()
        S_ = coo_matrix((np.full(on_support.sum(), 10.0), (np.arange(on_support.sum()), np.flatnonzero(on_support))), shape=(on_support.sum(), n_)).tocsr()
        M_ = sparse_vstack([D_, S_]).tocsc()
        course_of_stone = np.round(spsolve((M_.T @ M_).tocsc(), M_.T @ np.concatenate([value, np.zeros(on_support.sum())]))).astype(int)
        ok_ = np.abs(course_of_stone[rows[:, 1]] - course_of_stone[rows[:, 0]] - value) < 0.5
        print(f"   stones as built: {len(rows)} shared joints, {100 * ok_.mean():.0f} % agree with the course numbers 0 - {course_of_stone.max()}")
        # every triangle under a stone (its centroid moved along the surface normal onto the stone's extrados face lies
        # inside that face) wants phi = its course + 1/2; the triangles also take that stone as their voussoir (below)
        inside = np.full(len(F), -1)
        _, near_ = cKDTree(np.array([l_.mean(0) for l_ in loops])).query(centroid, k=8)
        for i_, l_ in enumerate(loops):
            o_ = l_.mean(0)
            n_ = np.sum(np.cross(l_ - o_, np.roll(l_, -1, 0) - o_), axis=0)
            n_ /= np.linalg.norm(n_)
            e1 = l_[0] - o_
            e1 -= (e1 @ n_) * n_
            e1 /= np.linalg.norm(e1)
            e2 = np.cross(n_, e1)
            ts_ = np.flatnonzero((near_ == i_).any(1) & (inside < 0))
            if not len(ts_):
                continue
            c_ = centroid[ts_]
            m_ = normal[ts_]
            q_ = c_ + (((o_ - c_) @ n_) / (m_ @ n_))[:, None] * m_
            x_, y_ = (q_ - o_) @ e1, (q_ - o_) @ e2
            px, py = (l_ - o_) @ e1, (l_ - o_) @ e2
            qx, qy = np.roll(px, -1), np.roll(py, -1)
            cross = ((py[None] > y_[:, None]) != (qy[None] > y_[:, None])) & \
                    (x_[:, None] < (qx - px)[None] * (y_[:, None] - py[None]) / (qy - py + 1e-12)[None] + px[None])
            inside[ts_[cross.sum(1) % 2 == 1]] = i_
        target = np.zeros(len(V)); weight_v = np.zeros(len(V))
        have = inside >= 0
        for k_ in range(3):
            np.add.at(target, F[have, k_], area[have] * (course_of_stone[inside[have]] + 0.5))
            np.add.at(weight_v, F[have, k_], area[have])
        target = np.divide(target, weight_v, out=np.zeros_like(target), where=weight_v > 0)
        P_ = diags(FIT * weight_v)
        L = (L + P_).tocsr()
        rhs = rhs + P_ @ target
    fixed = support.copy()
    phi = np.zeros(len(V))
    if FIELD == "guides":
        # a few course lines given as input (GUIDES: polylines in plan, each with its course number): phi equals the
        # course number along them, every 2 cm, and follows the rules above in between
        plan = cKDTree(V[:, :2])
        for guide in json.load(urlopen(GUIDES))["guides"]:
            points = np.array(guide["points"], float)[:, :2]
            for a_, b_ in zip(points[:-1], points[1:]):
                n_ = max(2, int(np.linalg.norm(b_ - a_) / 0.02))
                _, v_ = plan.query(a_ + np.linspace(0, 1, n_)[:, None] * (b_ - a_))
                fixed[v_] = True
                phi[v_] = guide["course"]
    free = np.flatnonzero(~fixed)
    phi[free] = spsolve(L[free][:, free].tocsc(), rhs[free] - L[free][:, fixed] @ phi[fixed])
else:
    shrink = HEIGHT[0] - HEIGHT[1]
    phi = -farthest / shrink * np.log(1 - shrink * geodesic / (farthest * HEIGHT[0]))
grad = (G @ phi).reshape(-1, 3)
cosine = np.abs(np.einsum("ij,ij->i", grad, flow)) / (np.linalg.norm(grad, axis=1) + 1e-12)
off = np.degrees(np.arccos(np.clip(cosine, 0, 1)))
clear = anisotropy > 0.3
print(f"   phi: 0 - {phi.max():.2f}, course lines off the force flow by {np.average(off[clear], weights=area[clear]):.1f} deg on average "
      f"where it has a clear direction ({100 * area[clear].sum() / area.sum():.0f} % of the surface)")

# 4. the course curves phi = k + 1/2: marching triangles, chained into polylines
def isolines(c, field=None, where=True):
    """the curves phi = c (or field = c, in the triangles where), as a list of (points, closed)."""
    g_ = (phi if field is None else field) - c
    g_[g_ == 0] = 1e-12                              # a vertex exactly on the curve (on a guide) counts as above it
    f = g_[F]
    points, links = {}, {}
    for t in np.flatnonzero((f.min(1) < 0) & (f.max(1) > 0) & where):
        keys = []
        for k in range(3):
            i, j = F[t, k], F[t, (k + 1) % 3]
            if g_[i] * g_[j] < 0:
                key = (min(i, j), max(i, j))
                s = g_[key[0]] / (g_[key[0]] - g_[key[1]])
                points[key] = V[key[0]] + s * (V[key[1]] - V[key[0]])
                keys.append(key)
        a, b = keys
        links.setdefault(a, []).append(b)
        links.setdefault(b, []).append(a)
    curves, seen = [], set()
    for start in [key for key, n in links.items() if len(n) == 1] + list(links):
        if start in seen:
            continue
        chain, key = [start], start
        seen.add(start)
        while True:
            nxt = [n for n in links[key] if n not in seen]
            if not nxt:
                break
            key = nxt[0]
            chain.append(key)
            seen.add(key)
        closed = len(chain) > 2 and len(links[start]) == 2 and start in links[chain[-1]]
        if len(chain) > 2:
            curves.append((np.array([points[k] for k in chain]), closed))
    return curves

class Curve:
    """a polyline with its arc length, open or closed."""

    def __init__(self, points, closed):
        self.closed = closed
        self.points = np.vstack([points, points[:1]]) if closed else points
        self.s = np.concatenate([[0], np.cumsum(np.linalg.norm(np.diff(self.points, axis=0), axis=1))])
        self.length = self.s[-1]

    def at(self, s):
        s = np.mod(s, self.length) if self.closed else np.clip(s, 0, self.length)
        return np.column_stack([np.interp(s, self.s, self.points[:, d]) for d in range(3)])

    def samples(self, step=0.01):
        s = np.linspace(0, self.length, max(2, int(self.length / step)))
        return s, self.at(s)

K = int(np.floor(phi.max()))
courses = []                                          # per course curve: course k, the curve, the head joint positions s
for k in range(K + 1):
    for points, closed in isolines(k + 0.5):
        curve = Curve(points, closed)
        if curve.length < WIDTH / 2:
            continue
        n = max(3 if closed else 1, int(round(curve.length / WIDTH)))
        # 5. head joints every WIDTH, alternately a whole and a half voussoir at an open edge (Rippmann et al. 2016)
        if closed:
            s = np.arange(n) * curve.length / n
        elif k % 2 and n > 1:
            s = np.concatenate([[0], (np.arange(n) + 0.5) * curve.length / n, [curve.length]])
        else:
            s = np.linspace(0, curve.length, n + 1)
        courses.append([k, curve, s])
print(f"   {K + 1} courses, {len(courses)} course curves")

# 6. the bond: every head joint moves towards halfway between the head joints of the courses above and below
# (Rippmann and Block 2018, Fig. 13), no closer than a third of a voussoir to the next joint in its own course
for _ in range(STAGGER):
    joints = {}
    for k, curve, s in courses:
        joints.setdefault(k, []).append(curve.at(s if curve.closed else s[1:-1]))
    joints = {k: np.vstack(j) for k, j in joints.items()}
    for course in courses:
        k, curve, s = course
        others = [joints[kk] for kk in (k - 1, k + 1) if kk in joints and len(joints[kk])]
        if not others:
            continue
        where, points = curve.samples()
        distance, nearest = cKDTree(points).query(np.vstack(others))
        mark = np.sort(where[nearest[distance < HEIGHT[0]]])
        if curve.closed:
            mark = np.concatenate([mark - curve.length, mark, mark + curve.length])
            s_ = np.concatenate([s[-1:] - curve.length, s, s[:1] + curve.length])
        else:
            s_ = s
        new = s.copy()
        for j in range(len(s)) if curve.closed else range(1, len(s) - 1):
            jj = j + 1 if curve.closed else j
            a, b = s_[jj - 1], s_[jj + 1]
            target = 0.5 * (a + b)
            left, right = mark[mark < s[j]], mark[mark > s[j]]
            if len(left) and len(right) and right[0] - left[-1] < 2 * WIDTH:
                target = 0.5 * target + 0.25 * (left[-1] + right[0])
            new[j] = s[j] + 0.3 * (target - s[j])
            new[j] = np.clip(new[j], a + WIDTH / 3, b - WIDTH / 3) if b - a > 2 * WIDTH / 3 else 0.5 * (a + b)
        course[2] = np.sort(np.mod(new, curve.length)) if curve.closed else new

# 7. the voussoirs: every triangle goes to the voussoir of the closest course curve of its course (its phi rounded
# down), between the head joints there; so a bed joint follows phi = k and a head joint runs square to the course
# curve, with the force. A sliver of a course with no course curve of its own (at a ridge) joins the closest one.
centroid_phi = phi[F].mean(1)
course_of_triangle = np.clip(np.floor(centroid_phi), 0, K).astype(int)
first, samples, owner, where = [], [], [], []
offset = 0
for n, (k, curve, s) in enumerate(courses):
    first.append(offset)
    offset += len(s) if curve.closed else len(s) - 1
    w, p = curve.samples()
    samples.append(p)
    owner.append(np.full(len(w), n))
    where.append(w)
samples, owner, where = np.vstack(samples), np.concatenate(owner), np.concatenate(where)
course_k = np.array([c[0] for c in courses])
label = np.full(len(F), -1)
for k in range(K + 1):
    mine = np.flatnonzero(course_k[owner] == k)
    rows = np.flatnonzero(course_of_triangle == k)
    if not len(rows):
        continue
    distance, nearest = cKDTree(samples[mine]).query(centroid[rows]) if len(mine) else (np.full(len(rows), np.inf), None)
    near = distance < HEIGHT[0]
    if len(mine):
        n_, w_ = owner[mine[nearest[near]]], where[mine[nearest[near]]]
        for r, n__, w__ in zip(rows[near], n_, w_):
            k_, curve, s = courses[n__]
            j = np.searchsorted(s, w__) - 1
            label[r] = first[n__] + (j % len(s) if curve.closed else int(np.clip(j, 0, len(s) - 2)))
lonely = np.flatnonzero(label < 0)
if len(lonely):
    labelled = np.flatnonzero(label >= 0)
    _, nearest = cKDTree(centroid[labelled]).query(centroid[lonely])
    label[lonely] = label[labelled[nearest]]
print(f"   {len(lonely)} triangles ({100 * area[lonely].sum() / area.sum():.1f} % of the surface) at ridges joined the closest voussoir")

if FIELD == "built":
    # the voussoirs of the stones as built: every triangle takes the stone above it, the joints between stones (gaps of
    # a centimetre or two) the closest one, so bed and head joints follow the outlines of the stones
    label = inside.copy()
    gap = np.flatnonzero(label < 0)
    have = np.flatnonzero(label >= 0)
    label[gap] = label[have[cKDTree(centroid[have]).query(centroid[gap])[1]]]
    course_of_triangle = course_of_stone[label]

edge_triangles = {}
for t in range(len(F)):
    for k in range(3):
        key = (min(F[t, k], F[t, (k + 1) % 3]), max(F[t, k], F[t, (k + 1) % 3]))
        edge_triangles.setdefault(key, []).append(t)
inner_edges = np.array([key for key, t in edge_triangles.items() if len(t) == 2])
inner_pairs = np.array([t for t in edge_triangles.values() if len(t) == 2])

if FIELD in ("lines", "patches"):
    # the voussoirs from drawn lines (LINES: course lines and head joints, polylines on the middle surface of the vault):
    # every point goes onto the thrust surface, every segment is walked from triangle to triangle straight to its end, a
    # line that ends free is carried on to the edge of the surface (REACH at most); the edges of the surface crossed on
    # the way are joints, and the triangles that hang together without crossing a joint are one voussoir
    drawn = json.load(urlopen(LINES))
    course_lines = [np.array(line, float) for line in drawn["courses"]]
    head_joints = [np.array(line, float) for line in drawn["joints"]] if JOINTS else []
    triangle_tree = cKDTree(centroid)

    # every drawn point onto the thrust surface: the closest of the triangles around it
    def onto_surface(point):
        _, near = triangle_tree.query(point, k=64)
        corners = np.stack([A[near], B[near], C[near]], axis=1)
        w = np.linalg.solve(np.stack([A[near] - C[near], B[near] - C[near], normal[near]], axis=2), (point - C[near])[:, :, None])[:, :, 0]
        on = np.where(((w[:, 0] >= 0) & (w[:, 1] >= 0) & (w[:, 0] + w[:, 1] <= 1))[:, None], point - w[:, 2:] * normal[near], np.inf)
        for k in range(3):                            # or on one of the three sides
            a, b = corners[:, k], corners[:, (k + 1) % 3]
            s_ = np.clip(np.einsum("ij,ij->i", point - a, b - a) / np.einsum("ij,ij->i", b - a, b - a), 0, 1)
            side = a + s_[:, None] * (b - a)
            closer = np.linalg.norm(side - point, axis=1) < np.linalg.norm(on - point, axis=1)
            on[closer] = side[closer]
        best = np.argmin(np.linalg.norm(on - point, axis=1))
        return near[best], on[best]

    if FIELD == "patches":
        # the course lines from the rough global subdivision of the vault (PATCHES): a few lines, each the geodesics on the
        # thrust surface through a few given points, bound strips, one from each support and one along each arm between
        # the openings and the edge. Inside a strip a course line is a blend of its two ends: the points where the distance
        # on the surface to the first curve (a support or a line; the heat method) is a given share of the sum of the
        # distances to both. Next to a support such a line is an offset of the support, next to a line an offset of that line.
        given = json.load(urlopen(PATCHES))
        heat = pp3d.MeshHeatMethodDistanceSolver(V, F)
        vertex_tree = cKDTree(V)

        geodesics = pp3d.EdgeFlipGeodesicSolver(V, F)

        def geodesic(points):
            """the line through the given points: from each to the next the shortest way on the thrust surface"""
            points = [onto_surface(np.array(point, float))[1] for point in points]
            at = [int(vertex_tree.query(point)[1]) for point in points]
            pieces = [geodesics.find_geodesic_path(a_, b_)[1:-1] if a_ != b_ else np.zeros((0, 3)) for a_, b_ in zip(at[:-1], at[1:])]
            return np.vstack([points[0]] + [row for piece, point in zip(pieces, points[1:]) for row in (piece, point)])

        def smoothed(points):
            """a cubic spline through points on the surface (a knot every KNOTS, the ends held). The thrust surface is the
            network in flat triangles, so the spline is left as it is, a centimetre off it, and not laid back on its folds."""
            curve = Curve(points, False)
            s_ = np.linspace(0, 1, max(8, int(curve.length / 0.02)))
            knots = np.concatenate([[0] * 3, np.linspace(0, 1, max(2, int(round(curve.length / KNOTS)) + 1)), [1] * 3])
            spline_ = make_lsq_spline(s_, curve.at(s_ * curve.length), knots, k=3, w=np.where((s_ == 0) | (s_ == 1), 100.0, 1.0))
            return spline_(np.linspace(0, 1, max(2, int(curve.length / 0.05))))

        def distance_to(line):
            dense = np.vstack([a_ + np.linspace(0, 1, max(2, int(np.linalg.norm(b_ - a_) / 0.01)))[:, None] * (b_ - a_) for a_, b_ in zip(line[:-1], line[1:])])
            return heat.compute_distance_multisource(np.unique(vertex_tree.query(dense)[1]).tolist())

        given_lines = {name: smoothed(geodesic(points)) for name, points in given["lines"].items()}
        given_lines.update({name: geodesic(points) for name, points in given["centre"].items()})   # with their corners
        pairs = np.array(list(edge_count))
        pairs = pairs[support[pairs].all(1)]              # the supports one by one: the support vertices that hang together
        group = connected_components(coo_matrix((np.ones(len(pairs)), pairs.T), shape=(len(V), len(V))), directed=False)[1]
        to_support = [heat.compute_distance_multisource(np.flatnonzero(support & (group == g_)).tolist())
                      for g_ in np.unique(group[support]) if (support & (group == g_)).sum() > 3]
        course_lines = list(given_lines.values())
        for patch in given["patches"]:
            last = given_lines[patch["to"]]
            to_last = distance_to(last)
            to_first = min(to_support, key=lambda d_: d_[vertex_tree.query(last)[1]].mean()) if patch["from"] == "support" else distance_to(given_lines[patch["from"]])
            share = to_first / np.maximum(to_first + to_last, 1e-9)
            between = np.einsum("ij,ij->i", (G @ to_first).reshape(-1, 3), (G @ to_last).reshape(-1, 3)) < 0
            # the course lines of the strip: its count, spaced evenly or graded (the course height grows by the factor
            # "grading" from the first end of the strip to the last; 1 = even)
            n_, g_ = patch["count"], patch.get("grading", 1.0)
            u_ = np.arange(1, n_ + 1) / (n_ + 1)
            for at in (u_ if abs(g_ - 1) < 1e-9 else (g_ ** u_ - 1) / (g_ - 1)):
                pieces = [Curve(points, False) for points, closed in isolines(at, share, between)]
                piece = min([c for c in pieces if c.length > 0.3], key=lambda c: (to_first + to_last)[vertex_tree.query(c.points)[1]].mean())
                course_lines.append(smoothed(piece.points))   # the level set follows the triangles and the corners of the support

        # a course line or head joint that ends within SNAP of another course line ends on it, at a point of that line
        def closest_on(line, point):
            a_, b_ = line[:-1], line[1:]
            s_ = np.clip(np.einsum("ij,ij->i", point - a_, b_ - a_) / np.einsum("ij,ij->i", b_ - a_, b_ - a_), 0, 1)
            n = np.argmin(np.linalg.norm(a_ + s_[:, None] * (b_ - a_) - point, axis=1))
            on = line[n] if s_[n] == 0 else line[n + 1] if s_[n] == 1 else a_[n] + s_[n] * (b_[n] - a_[n])
            return np.linalg.norm(on - point), n + s_[n], on

        added = [[] for _ in course_lines]
        for n_, line in enumerate(course_lines + head_joints):
            for end in (0, -1):
                distance, place, point, m = min(closest_on(other, line[end]) + (m,) for m, other in enumerate(course_lines) if m != n_)
                if distance < SNAP:
                    line[end] = point
                    if place % 1:
                        added[m].append((place, point))
        course_lines = [np.array([point for _, point in sorted([(float(n), point) for n, point in enumerate(line)] + extra, key=lambda x: x[0])])
                        for line, extra in zip(course_lines, added)]
        print(f"   patches: {len(given_lines)} lines given ({sum(len(c) for c in list(given['lines'].values()) + list(given['centre'].values()))} points), "
              f"{len(course_lines) - len(given_lines)} course lines generated in {len(given['patches'])} strips")

    courses_drawn = len(course_lines)
    drawn = course_lines + head_joints
    times, passing = {}, set()
    for line in drawn:
        passing.update(tuple(point) for point in line[1:-1])
        for point in line:
            times[tuple(point)] = times.get(tuple(point), 0) + 1
    nodes = np.array(list(times) if FIELD == "lines" else [point for point, n in times.items() if n > 1])

    def walk(t, p, q, goal):
        """cut the edges of the surface from triangle t at p straight towards q, up to triangle goal; the triangle reached."""
        d = q - p
        length = np.linalg.norm(d)
        m = np.cross(d, normal[t] + (normal[goal] if goal >= 0 else normal[t]))
        came = None
        for _ in range(100000):
            if t == goal:
                break
            side = (V[F[t]] - p) @ m
            side[side == 0] = 1e-12
            leave = None
            for k in range(3):
                a, b = F[t, k], F[t, (k + 1) % 3]
                key = (min(a, b), max(a, b))
                if side[k] * side[(k + 1) % 3] < 0 and key != came:
                    along = (V[a] + side[k] / (side[k] - side[(k + 1) % 3]) * (V[b] - V[a]) - p) @ d / length
                    if leave is None or along > leave[0]:
                        leave = along, key
            if leave is None or leave[0] > length:
                break
            came = leave[1]
            crossed.add(came)
            if len(edge_triangles[came]) == 1:
                return -1                              # over the edge of the surface
            t = [n for n in edge_triangles[came] if n != t][0]
        return t

    crossed, lost, as_drawn = set(), 0, []
    for n_, line in enumerate(drawn):
        as_drawn += list(zip(line[:-1], line[1:]))
        where = [onto_surface(point) for point in line]
        # an end that no line passes (for a head joint: that no line touches) is free, and carried on
        free = [tuple(line[end]) not in passing and (n_ < courses_drawn or times[tuple(line[end])] == 1) for end in (0, -1)]
        if free[0]:
            (t0, a_), (t1, b_) = where[:2]
            walk(t0, a_, a_ + REACH * (a_ - b_) / np.linalg.norm(a_ - b_), -2)
        for n, ((t0, a_), (t1, b_)) in enumerate(zip(where[:-1], where[1:])):
            if free[1] and n == len(line) - 2:
                walk(t0, a_, b_ + REACH * (b_ - a_) / np.linalg.norm(b_ - a_), -2)
            else:
                reached = walk(t0, a_, b_, t1)
                if reached not in (t1, -1):           # stopped at the side of the last triangle: that side is crossed too
                    sides = lambda t: {(min(F[t, k], F[t, (k + 1) % 3]), max(F[t, k], F[t, (k + 1) % 3])) for k in range(3)}
                    shared = sides(reached) & sides(t1)
                    crossed.update(shared)
                    if not shared:                    # or at a corner: the same walk from the other end
                        lost += walk(t1, b_, a_, reached) != reached
    cut = np.array([tuple(key) in crossed for key in inner_edges])
    label = connected_components(coo_matrix((np.ones((~cut).sum()), inner_pairs[~cut].T), shape=(len(F), len(F))), directed=False)[1]
    course_of_triangle = np.zeros(len(F), int)
    print(f"   drawn lines: {courses_drawn} course lines and {len(drawn) - courses_drawn} head joints, {len(times)} points, "
          f"{cut.sum()} edges of the surface cut, {lost} segments ended beside the triangle of their end point")

# 8. clean up: a voussoir keeps only its largest connected piece, and pieces or voussoirs smaller than a quarter of
# the target size go to the neighbour they share the longest joint with
smallest = 0.0 if FIELD == "built" else 0.004 if FIELD in ("lines", "patches") else 0.25 * WIDTH * HEIGHT[1]
for _ in range(10):
    same = label[inner_pairs[:, 0]] == label[inner_pairs[:, 1]]
    pieces = connected_components(coo_matrix((np.ones(same.sum()), inner_pairs[same].T), shape=(len(F), len(F))), directed=False)[1]
    piece_area = np.bincount(pieces, weights=area)
    biggest = np.zeros(label.max() + 1, int) - 1
    order = np.argsort(-piece_area[pieces])
    for t in order:
        if biggest[label[t]] < 0:
            biggest[label[t]] = pieces[t]
    loose = (pieces != biggest[label]) | (piece_area[pieces] < smallest)
    if not loose.any():
        break
    a, b = inner_pairs[:, 0], inner_pairs[:, 1]
    across = pieces[a] != pieces[b]
    votes = {}
    for x, y in zip(np.concatenate([a[across], b[across]]), np.concatenate([b[across], a[across]])):
        if loose[x] and not loose[y]:
            votes.setdefault(pieces[x], {}).setdefault(label[y], 0)
            votes[pieces[x]][label[y]] += 1
    if not votes:
        break
    for piece, others in votes.items():
        label[pieces == piece] = max(others, key=others.get)
used, label = np.unique(label, return_inverse=True)
course_of = np.zeros(len(used), int)
course_of[label] = course_of_triangle
print(f"   {len(used)} voussoirs")

# 9. the joints: the edges between triangles of two voussoirs (and the free edges), smoothed into straight-ish lines
# between their corners, so that both neighbours keep the same, shared joint
boundary = [key for key, t in edge_triangles.items() if len(t) == 1 or label[t[0]] != label[t[1]]]
on_rim = np.zeros(len(V), bool)
for key, t in edge_triangles.items():
    if len(t) == 1:
        on_rim[list(key)] = True
links = [[] for _ in V]
for i, j in boundary:
    links[i].append(j)
    links[j].append(i)
smooth = np.array([len(n) == 2 and not on_rim[i] for i, n in enumerate(links)])
idx = np.flatnonzero(smooth)
pair = np.array([links[i] for i in idx])
X = V.copy()
for _ in range(0 if FIELD in ("lines", "patches") else 200):
    X[idx] = 0.5 * X[idx] + 0.25 * (X[pair[:, 0]] + X[pair[:, 1]])
if FIELD in ("lines", "patches"):
    # the joints run along edges of the surface next to the drawn lines: every vertex of a joint moves onto the closest
    # drawn line (a vertex where three voussoirs meet onto the closest drawn point)
    fine = np.vstack([a_ + np.linspace(0, 1, max(2, int(np.linalg.norm(b_ - a_) / 0.002)))[:, None] * (b_ - a_) for a_, b_ in as_drawn])
    count = np.array([len(n) for n in links])
    on_joint = np.flatnonzero((count >= 2) & ~on_rim)
    target = fine[cKDTree(fine).query(V[on_joint])[1]]
    corner = count[on_joint] >= 3
    distance, nearest = cKDTree(nodes).query(V[on_joint[corner]])
    target[corner] = np.where((distance < 0.12)[:, None], nodes[nearest], target[corner])
    X[on_joint] = target

# outlines: the boundary loop of every voussoir, from its triangles' edges
loops = [[] for _ in used]
next_of = [dict() for _ in used]
for t in range(len(F)):
    b = label[t]
    for k in range(3):
        i, j = F[t, k], F[t, (k + 1) % 3]
        key = (min(i, j), max(i, j))
        if len(edge_triangles[key]) == 1 or label[edge_triangles[key][0]] != label[edge_triangles[key][1]]:
            next_of[b][i] = j
polygons, split = [], 0
for b in range(len(used)):
    nxt = next_of[b]
    rings, seen = [], set()
    for start in nxt:
        if start in seen:
            continue
        ring, i = [], start
        while i not in seen and i in nxt:
            seen.add(i)
            ring.append(i)
            i = nxt[i]
        rings.append(ring)
    split += len(rings) > 1
    ring = max(rings, key=len)
    polygons.append(X[ring])
print(f"   {split} voussoirs with more than one outline (a hole or two parts)")

# the tiles as one polygon mesh, as the stone pattern of the vault: a face per voussoir, its corners the points where
# three voussoirs meet (at a T-junction too, so the face along the through line has that point as well and the
# neighbours share every edge) or where a joint meets the edge of the surface; along the edge of the surface a point
# every RIM_STEP keeps it curved
degree = np.array([len(n) for n in links])
corners = degree >= 3
rim_next = {}
for i, j in boundary:
    if on_rim[i] and on_rim[j] and len(edge_triangles[(min(i, j), max(i, j))]) == 1:
        rim_next.setdefault(i, []).append(j)
        rim_next.setdefault(j, []).append(i)
seen = set()
for start in rim_next:                                 # along each loop of the edge: a point every RIM_STEP, so it stays curved
    if start in seen:
        continue
    loop, i, before = [], start, None
    while i not in seen:
        seen.add(i)
        loop.append(i)
        i, before = next((j for j in rim_next[i] if j != before), rim_next[i][0]), i
    run = 0.0
    for a_, b_ in zip(loop, loop[1:] + loop[:1]):
        run = 0.0 if corners[a_] else run + np.linalg.norm(X[b_] - X[a_])
        if run > RIM_STEP:
            corners[b_], run = True, 0.0
faces = []
for b in range(len(used)):
    nxt, seen, rings = next_of[b], set(), []
    for start in nxt:
        ring, i = [], start
        while i not in seen and i in nxt:
            seen.add(i)
            ring.append(i)
            i = nxt[i]
        if ring:
            rings.append(ring)
    ring = max(rings, key=len)
    face = [i for i in ring if corners[i]]
    faces.append(face if len(face) >= 3 else ring[:: max(1, len(ring) // 6)])
keys = {v: k for k, v in enumerate(sorted({i for face in faces for i in face}))}
tiles = Mesh.from_vertices_and_faces(X[sorted(keys)].tolist(), [[keys[i] for i in face] for face in faces])
shared = {}
for face in tiles.faces():
    for u_, w_ in tiles.face_halfedges(face):
        shared[frozenset((u_, w_))] = shared.get(frozenset((u_, w_)), 0) + 1
print(f"   tiles: one mesh of {tiles.number_of_faces()} faces and {tiles.number_of_vertices()} vertices, {sum(c == 2 for c in shared.values())} "
      f"edges shared by two tiles, {sum(c == 1 for c in shared.values())} on the edge of the vault, {sum(c > 2 for c in shared.values())} by more")


# 10. the voussoirs as solids: the outline offset along the surface normal by half the thickness of the stones as built
tree = cKDTree(V)
blocks, tops, mass = [], [], []
patch = np.bincount(label, weights=area)
for b, polygon in enumerate(polygons):
    _, nearest = tree.query(polygon)
    n = vertex_normal[nearest]
    zb, zt = stone(polygon[:, :2])
    t = np.clip((zt - zb) * np.abs(n[:, 2]), 0.04, 0.4)
    top, bottom = polygon + 0.5 * t[:, None] * n, polygon - 0.5 * t[:, None] * n
    m = len(polygon)
    faces = [list(range(m)), list(range(2 * m - 1, m - 1, -1))] + [[(i + 1) % m, m + (i + 1) % m, m + i, i] for i in range(m)]
    blocks.append(Mesh.from_vertices_and_faces(np.vstack([top, bottom]).tolist(), faces))
    tops.append(np.vstack([top, top[:1]]))
    mass.append(DENSITY * patch[b] * t.mean())
mass = np.array(mass)

# 11. the stones as built: weight, and the edges of the face that looks outwards (the extrados), for the joint check
def closed_volume(mesh):
    total = 0.0
    for face in mesh.faces():
        loop = np.array(mesh.face_coordinates(face))
        for i in range(1, len(loop) - 1):
            total += np.dot(loop[0], np.cross(loop[i], loop[i + 1]))
    return abs(total) / 6

built = np.array([DENSITY * closed_volume(s_) for s_ in stones])
built_edges, new_edges = [], []
for s_ in stones:
    centre = np.array(s_.centroid())
    _, nearest = tree.query(centre)
    face = max(s_.faces(), key=lambda f: np.dot(s_.face_normal(f), vertex_normal[nearest]) * (s_.face_area(f) > 0.02))
    loop = np.array(s_.face_coordinates(face))
    if FIELD in ("lines", "patches"):                 # drawn on the middle surface: every corner halfway to the intrados
        below = {}
        for other in s_.faces():
            ring = s_.face_vertices(other)
            for a_, b_ in zip(ring, ring[1:] + ring[:1]):
                if (a_ in s_.face_vertices(face)) != (b_ in s_.face_vertices(face)):
                    below[a_ if a_ in s_.face_vertices(face) else b_] = b_ if a_ in s_.face_vertices(face) else a_
        loop = 0.5 * (loop + np.array([s_.vertex_coordinates(below[v]) for v in s_.face_vertices(face)]))
    if FIELD == "patches":                            # the generated lines lie on the thrust surface: the outline is laid on it too
        ring = np.vstack([loop, loop[:1]])
        loop = np.array([onto_surface(a_ + s_ * (b_ - a_))[1] for a_, b_ in zip(ring[:-1], ring[1:])
                         for s_ in np.linspace(0, 1, max(2, int(np.linalg.norm(b_ - a_) / 0.1)), endpoint=False)])
    built_edges += list(zip(loop, np.roll(loop, -1, 0)))
for top, polygon in zip(tops, polygons):              # the extrados outlines, as for the stones (or the middle ones)
    if FIELD in ("lines", "patches"):
        top = np.vstack([polygon, polygon[:1]])
    new_edges += list(zip(top[:-1], top[1:]))

triangle_tree = cKDTree(centroid)

course_direction = grad / (np.linalg.norm(grad, axis=1)[:, None] + 1e-12)

def joints(segments, field, mask):
    """length shares of joints square to a direction field within 30 deg (bed joints), along it, and in between."""
    a, b = np.array([s_[0] for s_ in segments]), np.array([s_[1] for s_ in segments])
    d = b - a
    length_ = np.linalg.norm(d, axis=1)
    _, t = triangle_tree.query(0.5 * (a + b))
    keep = mask[t] & (length_ > 1e-6)
    angle = np.degrees(np.arccos(np.clip(np.abs(np.einsum("ij,ij->i", d, field[t])) / (length_ + 1e-12), 0, 1)))
    w = length_ * keep
    return w[angle > 60].sum() / w.sum(), w[angle < 30].sum() / w.sum(), w[(angle >= 30) & (angle <= 60)].sum() / w.sum()

for name, count, weight, segments in (("new", len(blocks), mass, new_edges), ("as built", len(stones), built, built_edges)):
    bed_, head_, rest_ = joints(segments, flow, anisotropy > 0.3)
    print(f"   {name:8s}: {count} voussoirs, {weight.sum() / 1000:.1f} t, {np.percentile(weight, 5):.0f} - {np.percentile(weight, 95):.0f} kg "
          f"(5 - 95 %), joints {100 * bed_:.0f} % across the force, {100 * head_:.0f} % along it, {100 * rest_:.0f} % in between")
bed_, head_, rest_ = joints(built_edges, course_direction, np.ones(len(F), bool))
print(f"   the stones as built against the new courses: {100 * bed_:.0f} % of their joint length runs with the courses, "
      f"{100 * head_:.0f} % across them, {100 * rest_:.0f} % in between")

# the pattern measured against the stones as built, in plan: both joint networks sampled every centimetre (as pixels of
# 1 cm), every sample's distance to the closest joint of the other network, away from the outline (8 cm), for all joints
# and for the bed joints (across the force) alone. Courses of 40 - 80 cm put at random give about a third within 10 cm.
in_space = 3 if FIELD in ("lines", "patches") else 2               # the drawn lines are measured where they are, not in plan
rim_tree = cKDTree(V[rim, :in_space])

def samples(segments, bed_only):
    a, b = np.array([s_[0] for s_ in segments]), np.array([s_[1] for s_ in segments])
    _, t = triangle_tree.query(0.5 * (a + b))
    d = b - a
    across = np.abs(np.einsum("ij,ij->i", d, flow[t])) < np.cos(np.radians(45)) * np.linalg.norm(d, axis=1)
    out = [p_[:in_space] + s_ * (q_[:in_space] - p_[:in_space]) for p_, q_, keep in zip(a, b, across | (not bed_only))
           if keep for s_ in np.linspace(0, 1, max(2, int(np.linalg.norm(q_[:in_space] - p_[:in_space]) / 0.01)))]
    out = np.array(out)
    return out[rim_tree.query(out)[0] > 0.08]

for kind, bed_only in (("all joints", False), ("bed joints", True)):
    new_, built_ = samples(new_edges, bed_only), samples(built_edges, bed_only)
    to_built, to_new = cKDTree(built_).query(new_)[0], cKDTree(new_).query(built_)[0]
    print(f"   {kind}: new to built {100 * to_built.mean():.1f} cm on average, {100 * np.mean(to_built < 0.05):.0f} / "
          f"{100 * np.mean(to_built < 0.10):.0f} % within 5 / 10 cm; built to new {100 * to_new.mean():.1f} cm, "
          f"{100 * np.mean(to_new < 0.05):.0f} / {100 * np.mean(to_new < 0.10):.0f} %; within 1 / 2 cm: "
          f"{100 * np.mean(to_built < 0.01):.0f} / {100 * np.mean(to_built < 0.02):.0f} % and {100 * np.mean(to_new < 0.01):.0f} / {100 * np.mean(to_new < 0.02):.0f} %")

# viewer, from above with the leg at the bottom as in the papers' figures: the course stripes (the bed joints phi = k
# on the thrust surface), the new voussoirs (courses in two alternating greys) and the stones as built

box = form.aabb()
step = box.xsize + 2.0
to_left = [Translation.from_vector([-i * step, 0.0, 0.0]) for i in range(4)]
viewer = Viewer()
viewer.config.renderer.show_grid = False
middle = [box.xmin + box.xsize / 2 - 1.5 * step, box.ymin + box.ysize / 2, 0.0]
viewer.renderer.camera.target = middle
viewer.renderer.camera.fov = 8.0                  # nearly parallel projection, like the figures
viewer.renderer.camera.position = [middle[0], middle[1] + 0.01, 1.1 * step / np.tan(np.radians(4.0))]

surface = Mesh.from_vertices_and_faces(V.tolist(), F.tolist())
group = viewer.scene.add_group(name="course stripes")
group.add(surface, facecolor=Color.grey().lightened(80), show_lines=False)
for k in range(1, K + 1) if FIELD not in ("lines", "patches") else []:
    for points, closed in isolines(k):
        points = np.vstack([points, points[:1]]) if closed else points
        group.add(Polyline(points.tolist()), linecolor=Color.black(), linewidth=1.5)
for points in [V[[i, j]] for (i, j), c in edge_count.items() if c == 1]:
    group.add(Polyline(points.tolist()), linecolor=Color.black(), linewidth=1.5)
if FIELD in ("lines", "patches"):                # the course lines: drawn in black, those generated in a strip thinner
    for n_, line in enumerate(drawn[:courses_drawn]):
        is_given = FIELD == "lines" or n_ < len(given_lines)
        group.add(Polyline((line + [0.0, 0.0, 0.08]).tolist()), linecolor=Color.black(), linewidth=3.5 if is_given else 1.2)
if FIELD == "guides":
    plan = cKDTree(V[:, :2])
    for guide in json.load(urlopen(GUIDES))["guides"]:
        points = np.array(guide["points"], float)[:, :2]
        points = np.column_stack([points, V[plan.query(points)[1], 2] + 0.05])
        group.add(Polyline(points.tolist()), linecolor=Color.blue(), linewidth=4.0)

light, dark = Color.grey().lightened(70), Color.grey().lightened(35)
group = viewer.scene.add_group(name="new voussoirs")
for block, k in zip(blocks, course_of):
    group.add(block.transformed(to_left[1]), facecolor=light if k % 2 or FIELD in ("built", "lines", "patches") else dark, show_lines=False)
for top in tops:
    group.add(Polyline(top.tolist()).transformed(to_left[1]), linecolor=Color.black(), linewidth=1.5)
group = viewer.scene.add_group(name="tiles, one mesh")
group.add(tiles.transformed(to_left[3]), facecolor=Color.grey().lightened(80), linecolor=Color.black(), linewidth=1.5)
group = viewer.scene.add_group(name="stones as built")
for s_ in stones:
    group.add(s_.transformed(to_left[2]), facecolor=Color.grey().lightened(55), linecolor=Color.black(), linewidth=1.5)

tags = viewer.scene.add_group(name="labels")
for i, text in enumerate([f"{courses_drawn} drawn course lines" if FIELD == "lines" else f"{len(given_lines)} lines given, {courses_drawn - len(given_lines)} generated" if FIELD == "patches" else f"{K + 1} courses", f"{len(blocks)} voussoirs", f"{len(stones)} stones as built", f"{tiles.number_of_faces()} tiles, one mesh"]):
    tags.add(Tag(text, [box.xmin + box.xsize / 2 - i * step + 1.0, box.ymax + 1.2, 0.0]))
viewer.show()
```
