Hypar formwork, fd_hypar_formwork.py: the design process of a cable-net and fabric formwork for a concrete shell, from the target shape to the cable cut lengths and the fabric cutting patterns, on the hypar prototype of Veenendaal and Block.

Source: Veenendaal, Block, "Design process for prototype concrete shells using a hybrid cable-net and fabric formwork", Engineering Structures 75, 2014, pp. 39-50, Sect. 3 and Fig. 7 (https://doi.org/10.1016/j.engstruct.2014.05.036, https://brg.ethz.ch/publications/87). The eight steps of Fig. 7 are the eight numbered steps of the script:

1. target shape: a hypar with straight edges, 1.8 m x 1.8 m x 1.2 m (Sect. 3.1). The shape optimization of Sect. 3.2 is left out: the target is given, as the caption of Fig. 7 allows.
2. cable-net topology: cables along the principal directions, drawn as geodesics between their end points, and nodes where they cross (Sect. 3.3). 20 cables as in the paper; the ends of the two families alternate along the frame, so one cable ends at each point. Mesh width mean 23 cm (Table 2: 21 to 23 cm).
3. cutting patterns: the standing cables are the seams, every other one, so the strips can be laid over the net without sliding down (Sect. 3.4). Each face of a strip gets its minimal triangulation (no new points, the shortest diagonals: a quad is split on its shorter diagonal), and the triangles are flattened by least squares on their edge lengths. The patterns are not shrunk for prestress, as in the paper (`compensate` does it if wanted).
4. target loads: tributary area of each node x 2.5 cm x 24 kN/m3 (Sect. 3.5).
5. best fit: the force densities so that the net under the wet concrete takes the target shape (Sect. 3.6), by Gauss-Newton on the force densities with an exact Jacobian. A small weight on the force densities picks the smallest prestress that fits; force density at least 0.2 kN/m, so the arching cables stay taut.
6. materialization: 2 mm stainless steel cable, E = 195 kN/mm2, strength 3.7 kN; unstressed lengths l0 = l / (1 + f / EA), Eq. (6) (Sect. 3.7). The script prints the cut length of each cable and the marks of its clamps.
7. static analysis: the net with these cables and without the concrete, by dynamic relaxation with `compas_dr` (Sect. 3.8).
8. external frame: the anchor forces it has to carry (Sect. 4.1).

Result: 6 patterns of 5 to 42 triangles, 3.690 m2 for a surface of 3.679 m2, edge strain within 0.8 %; deviation from the target mean 0.1 mm, max 0.8 mm; forces 0.12 to 0.46 kN after casting and 0.22 to 0.32 kN before, a smaller range, as in Fig. 13; 27 m of cable. The paper reports a strength of 13.5 x the largest force, here 8.0 x.

The functions are general. Steps 1 and 2 need the target as a height field `surface(x, y)`. Steps 3 to 8 only need a mesh, its cables as lists of vertices and its anchors, so they run on any form-found net: on the HiLo net of `mcp_brg_fd_compas_hilo_pattern`, with the coarse net of 33 cables as seams, `strips` and `cutting_pattern` give 107 patterns, 151 m2, edge strain within 1.4 %.

Viewer, in the colours of the HiLo figures (one tint, the strips in two alternating shades, cables dark grey, frame black): back row 1 target shape, 2 cable net, 4 target loads, 5 forces after casting, 7 forces before casting (line width by force); front row 3 the strips on the shell and the flat cutting patterns, as the branch of Fig. 7.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_dr 0.3.1`, `compas_viewer 2.0.2`, `scipy 1.18.1`.

```python
from math import pi

import numpy as np
from compas.colors import Color
from compas.colors import ColorMap
from compas.datastructures import Mesh
from compas.geometry import Polyline
from compas_dr.numdata import InputData
from compas_dr.solvers import dr_numpy
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer
from scipy.optimize import least_squares
from scipy.optimize import lsq_linear
from scipy.sparse import lil_matrix

# ==============================================================================
# Reusable functions, one per step of Veenendaal and Block 2014, Fig. 7.
# Steps 1 and 2 need the target as a height field z = surface(x, y).
# Steps 3 to 8 only need a mesh, so they also work on a form-found net such as HiLo.
# ==============================================================================


def geodesic(surface, a, b, n=40):
    """Step 2. The shortest path on z = surface(x, y) between the plan points a and b, as n + 1 points.

    A string of equal springs pulled tight on the surface: minimizing the sum of squared segment lengths
    gives the geodesic with equally long segments.
    """
    a, b = np.asarray(a, float), np.asarray(b, float)
    t = np.linspace(0, 1, n + 1)[1:-1, None]

    def points(inner):
        xy = np.vstack([a, inner.reshape(-1, 2), b])
        return np.column_stack([xy, surface(xy[:, 0], xy[:, 1])])

    result = least_squares(lambda inner: np.diff(points(inner), axis=0).ravel(), (a + t * (b - a)).ravel())
    return points(result.x)


def plan_intersection(p, q):
    """The first crossing in plan of the polylines p and q (arrays of points), or None."""
    for i in range(len(p) - 1):
        for j in range(len(q) - 1):
            a, b, c, d = p[i, :2], p[i + 1, :2], q[j, :2], q[j + 1, :2]
            m = np.array([b - a, c - d]).T
            if abs(np.linalg.det(m)) < 1e-12:
                continue
            s, t = np.linalg.solve(m, c - a)
            if 0 <= s <= 1 and 0 <= t <= 1:
                return a + s * (b - a)
    return None


def cable_net(surface, family_a, family_b, boundary):
    """Step 2. A mesh of the cable net: the geodesics of two families, cut at their crossings, inside a fixed boundary.

    family_a, family_b: lists of geodesics (arrays of points) from boundary to boundary.
    boundary: the plan corners of the rigid frame, in order.
    Returns the mesh, the cables of each family (lists of vertex keys) and the anchors.
    """
    cables, families = [], []
    for family, others in ((family_a, family_b), (family_b, family_a)):
        for cable in family:
            crossings = [x for x in (plan_intersection(cable, other) for other in others) if x is not None]
            if not crossings:
                continue  # a cable that crosses no other only ties the frame: left out
            start = cable[0, :2]
            cables.append(sorted([start, cable[-1, :2]] + crossings, key=lambda xy: np.linalg.norm(xy - start)))
            families.append(family is family_a)
    # the frame: corners and cable ends, in order along the boundary
    corners = [np.asarray(c, float) for c in boundary]
    frame = []
    for i, c0 in enumerate(corners):
        c1 = corners[(i + 1) % len(corners)]
        ends = [cable[k] for cable in cables for k in (0, -1)]
        on_side = [e for e in ends if abs((c1 - c0)[0] * (e - c0)[1] - (c1 - c0)[1] * (e - c0)[0]) < 1e-9 and 1e-9 < np.dot(e - c0, c1 - c0) < np.dot(c1 - c0, c1 - c0) - 1e-9]
        on_side.sort(key=lambda e: np.dot(e - c0, c1 - c0))
        frame.append([c0] + on_side)
    frame = [xy for side in frame for xy in side]
    lines = [(a, b) for cable in cables for a, b in zip(cable[:-1], cable[1:])]
    lines += list(zip(frame, frame[1:] + frame[:1]))
    lines = [([*a, 0.0], [*b, 0.0]) for a, b in lines]
    mesh = Mesh.from_lines(lines)
    mesh.delete_face(max(mesh.faces(), key=mesh.face_degree))  # the outside
    mesh.cull_vertices()
    for vertex in mesh.vertices():
        x, y = mesh.vertex_coordinates(vertex)[:2]
        mesh.vertex_attribute(vertex, "z", float(surface(np.array([x]), np.array([y]))[0]))
    # cables as vertex keys, frame vertices as anchors
    keys = list(mesh.vertices())
    xy = np.array(mesh.vertices_attributes("xy"))

    def key(point):
        return keys[int(np.argmin(np.linalg.norm(xy - point, axis=1)))]

    cables = [[key(point) for point in cable] for cable in cables]
    cables_a = [cable for cable, a in zip(cables, families) if a]
    cables_b = [cable for cable, a in zip(cables, families) if not a]
    anchors = [key(point) for point in frame]
    return mesh, cables_a, cables_b, anchors


def mesh_widths(mesh, cables):
    """Step 2. The lengths of the cable segments, the mesh width of Table 2."""
    return np.array([mesh.edge_length((u, v)) for cable in cables for u, v in zip(cable[:-1], cable[1:])])


def tributary_loads(mesh, thickness, density):
    """Step 4. The weight of the wet concrete on each vertex: its tributary area x thickness x density (kN)."""
    return {vertex: -mesh.vertex_area(vertex) * thickness * density for vertex in mesh.vertices()}


def fd_arrays(edges, anchors):
    """The nodes of a net (the vertices of its edges), their index, the branch-node matrix C and the free and fixed indices."""
    nodes = sorted({v for edge in edges for v in edge})
    index = {v: i for i, v in enumerate(nodes)}
    C = np.zeros((len(edges), len(nodes)))
    for k, (u, v) in enumerate(edges):
        C[k, index[u]], C[k, index[v]] = -1, 1
    fixed = [index[v] for v in anchors if v in index]
    free = [i for i in range(len(nodes)) if i not in set(fixed)]
    return nodes, index, C, free, fixed


def best_fit(mesh, edges, anchors, loads, qmin=0.2, weight=1e-4):
    """Step 5. The force density of every cable segment so that the net under the loads takes the shape of the mesh.

    Start from the linear least squares at the target (equilibrium of each free node, q >= qmin),
    then minimize the distance of the equilibrium nodes to the target nodes (Gauss-Newton with an exact Jacobian).
    The force densities are added to the residual with a small weight: a prestress that only scales up
    without changing the shape costs nothing otherwise, so this picks the smallest forces that fit.
    """
    nodes, index, C, free, fixed = fd_arrays(edges, anchors)
    X = np.array(mesh.vertices_attributes("xyz", keys=nodes))
    P = np.zeros_like(X)
    for vertex, pz in loads.items():
        if vertex in index:
            P[index[vertex], 2] = pz
    Cn, Cf = C[:, free], C[:, fixed]
    # linear start: Cn^T diag(C x) q = p for each coordinate
    U = C @ X
    A = np.vstack([Cn.T * U[:, k] for k in range(3)])
    q0 = lsq_linear(A, -P[free].T.ravel(), bounds=(qmin, np.inf)).x

    def solve(q):
        D = Cn.T * q
        return np.linalg.solve(D @ Cn, P[free] - D @ Cf @ X[fixed])

    def residual(q):
        return np.concatenate([(solve(q) - X[free]).ravel(), weight * q])

    def jacobian(q):
        xn = X.copy()
        xn[free] = solve(q)
        Dn = (Cn.T * q) @ Cn
        u = C @ xn
        J = np.stack([-np.linalg.solve(Dn, Cn.T * u[:, k]) for k in range(3)], axis=1)  # (free, 3, edges)
        return np.vstack([J.reshape(-1, len(edges)), weight * np.eye(len(edges))])

    result = least_squares(residual, q0, jac=jacobian, bounds=(qmin, np.inf), xtol=1e-12, ftol=1e-12)
    return result.x


def unstressed_lengths(forces, lengths, EA):
    """Step 6. Eq. (6): the cutting length of each segment before it is stretched by its force."""
    return lengths / (1 + forces / EA)


def static_analysis(xyz, edges, fixed, linit, E, radius, loads=None):
    """Step 7. The net with elastic cables of the given unstressed lengths, by dynamic relaxation (compas_dr).

    E in kN/mm2, radius in mm, lengths in m, loads in kN. Without loads: the net before casting.
    """
    loads = loads if loads is not None else [[0.0, 0.0, 0.0]] * len(xyz)
    m = len(edges)
    data = InputData(
        vertices=[list(p) for p in xyz],
        edges=edges,
        fixed=fixed,
        loads=loads,
        qpre=[0.0] * m,
        fpre=[0.0] * m,
        lpre=[0.0] * m,
        linit=list(linit),
        E=[E] * m,
        radius=[radius] * m,
    )
    return dr_numpy(data, kmax=20000, tol1=1e-6, tol2=1e-9)


def strips(mesh, seams):
    """Step 3. The fabric strips: the groups of faces between the seam cables (lists of vertex keys)."""
    cut = {frozenset(e) for seam in seams for e in zip(seam[:-1], seam[1:])}
    seen, groups = set(), []
    for start in mesh.faces():
        if start in seen:
            continue
        group, todo = [], [start]
        seen.add(start)
        while todo:
            face = todo.pop()
            group.append(face)
            for u, v in mesh.face_halfedges(face):
                other = mesh.halfedge_face((v, u))
                if other is not None and other not in seen and frozenset((u, v)) not in cut:
                    seen.add(other)
                    todo.append(other)
        groups.append(group)
    return groups


def minimal_triangulation(points):
    """Step 3. The triangulation of a polygon with the shortest total length of diagonals (dynamic programming).

    No new points: an n-gon gives n - 2 triangles, a quad is split on its shorter diagonal.
    Returns triangles as triples of positions in the polygon.
    """
    n = len(points)
    p = np.asarray(points, float)
    cost = np.zeros((n, n))
    split = np.zeros((n, n), dtype=int)
    for gap in range(2, n):
        for i in range(n - gap):
            j = i + gap
            best = None
            for k in range(i + 1, j):
                c = cost[i, k] + cost[k, j]
                c += np.linalg.norm(p[k] - p[i]) if k - i > 1 else 0.0
                c += np.linalg.norm(p[j] - p[k]) if j - k > 1 else 0.0
                if best is None or c < best:
                    best, split[i, j] = c, k
            cost[i, j] = best
    triangles, todo = [], [(0, n - 1)]
    while todo:
        i, j = todo.pop()
        if j - i < 2:
            continue
        k = split[i, j]
        triangles.append((i, k, j))
        todo += [(i, k), (k, j)]
    return triangles


def triangulate(mesh, faces):
    """Step 3. The faces of a strip as triangles, each face by its minimal triangulation, on the nodes of the net only."""
    points, triangles, index = [], [], {}
    for face in faces:
        keys = mesh.face_vertices(face)
        for v in keys:
            if v not in index:
                index[v] = len(points)
                points.append(mesh.vertex_coordinates(v))
        for i, j, k in minimal_triangulation(mesh.vertices_attributes("xyz", keys=keys)):
            triangles.append((index[keys[i]], index[keys[j]], index[keys[k]]))
    return np.array(points), np.array(triangles), index


def area(points, triangles):
    """The area of a triangle mesh (2D or 3D points)."""
    p = np.column_stack([points, np.zeros(len(points))]) if points.shape[1] == 2 else points
    a, b, c = p[triangles[:, 0]], p[triangles[:, 1]], p[triangles[:, 2]]
    return 0.5 * np.linalg.norm(np.cross(b - a, c - a), axis=1).sum()


def flatten(points, triangles):
    """Step 3. Unroll a triangle mesh into the plane with the least change of edge lengths.

    Start from the projection onto the mean plane of the strip, then relax all edges together by least squares.
    """
    edges = sorted({(min(u, v), max(u, v)) for t in triangles for u, v in zip(t, np.roll(t, -1))})
    edges = np.array(edges)
    length = np.linalg.norm(points[edges[:, 1]] - points[edges[:, 0]], axis=1)
    # start: the projection onto the plane normal to the mean normal of the triangles
    a, b, c = points[triangles[:, 0]], points[triangles[:, 1]], points[triangles[:, 2]]
    normal = np.cross(b - a, c - a).sum(axis=0)
    normal /= np.linalg.norm(normal)
    e1 = np.cross(normal, [1.0, 0, 0] if abs(normal[0]) < 0.9 else [0, 1.0, 0])
    e1 /= np.linalg.norm(e1)
    e2 = np.cross(normal, e1)
    uv = np.column_stack([points @ e1, points @ e2])
    # relax
    J = lil_matrix((len(edges), 2 * len(points)), dtype=int)
    for k, (u, v) in enumerate(edges):
        J[k, [2 * u, 2 * u + 1, 2 * v, 2 * v + 1]] = 1

    def residual(x):
        x = x.reshape(-1, 2)
        return (np.linalg.norm(x[edges[:, 1]] - x[edges[:, 0]], axis=1) - length) / length

    result = least_squares(residual, uv.ravel(), jac_sparsity=J, x_scale="jac")
    uv = result.x.reshape(-1, 2)
    strain = np.linalg.norm(uv[edges[:, 1]] - uv[edges[:, 0]], axis=1) / length - 1
    return uv, strain


def cutting_pattern(mesh, faces):
    """Step 3. The cutting pattern of a strip: its faces minimally triangulated and flattened."""
    points, triangles, index = triangulate(mesh, faces)
    uv, strain = flatten(points, triangles)
    return points, triangles, uv, strain, index


def compensate(uv, shrink):
    """Step 3. Shrink a pattern so that the fabric is tensioned once it is stretched over the net (0.0 in the paper)."""
    return uv * (1 - shrink)


# ==============================================================================
# The hypar prototype of Veenendaal and Block 2014: 1.8 m x 1.8 m x 1.2 m, straight edges.
# ==============================================================================

w, h = 1.8, 1.2
thickness, density = 0.025, 24.0  # m, kN/m3: the load case of the paper (1.5 cm shell + 1 cm sag of the fabric)
E, radius = 195.0, 1.0  # kN/mm2, mm: 2 mm INOX cable, EA = 195 pi = 613 kN
strength = 3.7  # kN


# 1. target shape: two high and two low corners, straight edges
def surface(x, y):
    u, v = x / w, y / w
    return h * (u + v - 2 * u * v)


def project(points):
    points = np.array(points, float)
    points[:, 2] = surface(points[:, 0], points[:, 1])
    return points


boundary = [(0, 0), (w, 0), (w, w), (0, w)]

# 2. cable-net topology: geodesics along the principal directions, the plan diagonals of the hypar.
#    Family a runs parallel to the diagonal between the low corners (the arching, standing cables),
#    family b parallel to the diagonal between the high corners (the hanging cables).
#    n cables per family, 2 n = 20 as in the paper. Family a is shifted by a quarter of the spacing,
#    so the ends of the two families alternate along the frame and only one cable ends at each point.
n = 10
spacing = 2 * w / n
offsets = [w * ((2 * k + 1) / n - 1) for k in range(n)]
family_a = [geodesic(surface, (max(c, 0), max(-c, 0)), (min(w + c, w), min(w - c, w))) for c in (c + spacing / 4 for c in offsets)]
family_b = [geodesic(surface, (max(c, 0), min(w + c, w)), (min(w + c, w), max(c, 0))) for c in offsets]
mesh, cables_a, cables_b, anchors = cable_net(surface, family_a, family_b, boundary)
cables = cables_a + cables_b
width = mesh_widths(mesh, cables)
print("2. cable net: {} cables, {} nodes ({} anchors), {} faces".format(len(cables), mesh.number_of_vertices(), len(anchors), mesh.number_of_faces()))
print("   mesh width (cm): mean {:.0f}, min {:.0f}, max {:.0f}, st. dev. {:.0f}".format(*(100 * np.array([width.mean(), width.min(), width.max(), width.std()]))))

# 3. cutting patterns: the standing cables are the seams, every other one, so the strips cannot slide down
seams = cables_a[::2]
patterns, patterns_index = [], []
for faces in strips(mesh, seams):
    points, triangles, uv, strain, index = cutting_pattern(mesh, faces)
    patterns.append((faces, points, triangles, compensate(uv, 0.0), strain))
    patterns_index.append(index)
    print(
        "3. pattern: {} triangles, {:.3f} m2 curved, {:.3f} m2 flat, edge strain {:.2%} to {:.2%}".format(
            len(triangles), area(points, triangles), area(uv, triangles), strain.min(), strain.max()
        )
    )
print("   {} patterns, fabric {:.3f} m2".format(len(patterns), sum(area(p[3], p[2]) for p in patterns)))

# 4. target loads
loads = tributary_loads(mesh, thickness, density)
anchored = set(anchors)
print("4. weight of the concrete on the free nodes: {:.3f} kN".format(-sum(p for v, p in loads.items() if v not in anchored)))

# 5. best fit: the force densities after casting
edges = [(u, v) for cable in cables for u, v in zip(cable[:-1], cable[1:])]
q = best_fit(mesh, edges, anchors, {v: p for v, p in loads.items() if v not in anchored})
nodes, index, _, free, fixed = fd_arrays(edges, anchors)
target = np.array(mesh.vertices_attributes("xyz", keys=nodes))
after = fd_numpy(
    vertices=target.tolist(),
    fixed=fixed,
    edges=[(index[u], index[v]) for u, v in edges],
    forcedensities=q.tolist(),
    loads=[[0, 0, loads[v] if v not in anchored else 0] for v in nodes],
)
deviation = np.linalg.norm(after.vertices - target, axis=1)
f_after = after.forces.ravel()
print("5. best fit: deviation from the target mean {:.1f} mm, max {:.1f} mm".format(1000 * deviation.mean(), 1000 * deviation.max()))
print("   forces after casting {:.3f} to {:.3f} kN".format(f_after.min(), f_after.max()))

# 6. materialization: cut lengths of the 2 mm cables, and the clamp marks along each cable
EA = E * pi * radius**2
l0 = unstressed_lengths(f_after, after.lengths.ravel(), EA)
print("6. materialization: EA {:.0f} kN, strength / max force {:.1f}".format(EA, strength / f_after.max()))
segment = {edge: k for k, edge in enumerate(edges)}
for i, cable in enumerate(cables):
    marks = np.cumsum([0.0] + [l0[segment[(u, v)]] for u, v in zip(cable[:-1], cable[1:])])
    if i in (len(cables_a) // 2, len(cables_a) + len(cables_b) // 2):
        print("   cable {}: cut {:.4f} m, clamp marks {}".format(i, marks[-1], np.round(marks, 4).tolist()))
print("   all cables: {:.2f} m".format(l0.sum()))

# 7. static analysis: the net before casting, without the concrete
before = static_analysis(after.vertices, [(index[u], index[v]) for u, v in edges], fixed, l0, E, radius)
f_before = np.asarray(before.forces).ravel()
print("7. before casting: forces {:.3f} to {:.3f} kN, nodes rise up to {:.1f} mm".format(f_before.min(), f_before.max(), 1000 * (before.xyz[:, 2] - after.vertices[:, 2]).max()))

# 8. external frame: the reactions it has to carry
reactions = -np.asarray(after.residuals)[fixed]
print("8. frame: largest anchor force {:.3f} kN, vertical reactions together {:.3f} kN".format(np.linalg.norm(reactions, axis=1).max(), abs(reactions[:, 2].sum())))

# ==============================================================================
# Viewer, in the colours of the HiLo figures: the strips in two alternating shades of one tint, cables dark grey,
# the frame black, forces as line widths. Back row, the main line of Fig. 7: 1 target shape, 2 cable net, 4 target loads,
# 5 forces after casting, 7 forces before casting. Front row, the branch: 3 the strips on the shell and flat.
# ==============================================================================

tint = Color.from_hex("#cddcf0")
shades = [tint, Color(*(0.86 * np.array(tint.rgb)))]
dark = Color.from_hex("#3c3c3c")
strip_of = {face: k for k, (faces, *_) in enumerate(patterns) for face in faces}
facecolor = {face: shades[strip_of[face] % 2] for face in mesh.faces()}
frame_edges = [edge for edge in mesh.edges_on_boundary()]
fmax = max(f_after.max(), f_before.max())
gap = 3.0
front = -1.2 * gap


def placed(xyz, dx, dy, angle=pi / 6):
    """Points turned about the centre of the plan, a low corner to the front as in Fig. 7, then moved by dx, dy."""
    c, s = np.cos(angle + pi / 4), np.sin(angle + pi / 4)
    return [[c * (x - w / 2) + s * (y - w / 2) + dx, -s * (x - w / 2) + c * (y - w / 2) + dy, z] for x, y, z in xyz]


def net_mesh(xyz, dx, dy):
    """The net mesh with its nodes at xyz, moved by dx, dy (the corners of the frame stay on the target)."""
    copy = mesh.copy()
    for vertex in copy.vertices():
        p = xyz[index[vertex]] if vertex in index else mesh.vertex_coordinates(vertex)
        copy.vertex_attributes(vertex, "xyz", placed([p], dx, dy)[0])
    return copy


def add_net(xyz, dx, dy, name, cables=True, forces=None, faces=None):
    """The net as opaque faces, its cables dark grey (wider for a larger force) and its frame black."""
    copy = net_mesh(xyz, dx, dy)
    viewer.scene.add(copy, name=name, facecolor=faces or tint, show_lines=False, show_points=False)
    group = viewer.scene.add_group(name=name + ": lines")
    if cables:
        for k, (u, v) in enumerate(edges):
            width = 1.5 if forces is None else 1.0 + 4.0 * forces[k] / fmax
            group.add(Polyline(copy.vertices_attributes("xyz", keys=[u, v])), linecolor=dark, linewidth=width)
    for u, v in frame_edges:
        group.add(Polyline(copy.vertices_attributes("xyz", keys=[u, v])), linecolor=Color.black(), linewidth=4)
    return copy, group


viewer = Viewer()
viewer.config.renderer.show_grid = False
viewer.renderer.view = "ortho"
viewer.renderer.camera.target = [2 * gap, -0.6 * gap, 0.3]
viewer.renderer.camera.position = [2 * gap, -0.6 * gap - 7.5, 5.2]

# 1. target shape
shell = Mesh.from_meshgrid(dx=w, nx=24)
for vertex in shell.vertices():
    shell.vertex_attributes(vertex, "xyz", placed(project([shell.vertex_coordinates(vertex)]), 0, 0)[0])
outline = [[x, y, float(surface(np.array([x]), np.array([y]))[0])] for x, y in boundary + boundary[:1]]
viewer.scene.add(shell, name="1 target shape", facecolor=tint, show_lines=False, show_points=False)
viewer.scene.add(Polyline(placed(outline, 0, 0)), linecolor=Color.black(), linewidth=4)

# 2. cable net
add_net(target, gap, 0, "2 cable net")

# 3. cutting patterns: the strips on the shell, the seams dark grey, and the flat patterns with their frame edges black
copy, group = add_net(target, gap, front, "3 strips", cables=False, faces=facecolor)
for seam in seams:
    group.add(Polyline(copy.vertices_attributes("xyz", keys=seam)), linecolor=dark, linewidth=2)
on_frame = {frozenset(edge) for edge in frame_edges}
x0 = 1.6 * gap
for k, (faces, points, triangles, uv, strain) in enumerate(patterns):
    # the flat pattern upright, its long side vertical, next to the previous one
    uv = uv - uv.mean(axis=0)
    _, vectors = np.linalg.eigh(np.cov(uv.T))
    uv = uv @ vectors[:, [0, 1]]
    uv[:, 0] += x0 - uv[:, 0].min()
    x0 = uv[:, 0].max() + 0.08
    flat = Mesh.from_vertices_and_faces([[x, front, y] for x, y in uv], triangles.tolist())
    viewer.scene.add(flat, name="3 pattern {}".format(k), facecolor=shades[k % 2], show_lines=False, show_points=False)
    vertex_of = {i: v for v, i in patterns_index[k].items()}
    for u, v in flat.edges_on_boundary():
        black = frozenset((vertex_of[u], vertex_of[v])) in on_frame
        viewer.scene.add(Polyline(flat.vertices_attributes("xyz", keys=[u, v])), linecolor=Color.black() if black else dark, linewidth=4 if black else 2)

# 4. target loads: a dark grey line under each free node, 10 m per kN
copy, group = add_net(target, 2 * gap, 0, "4 target loads")
for vertex in nodes:
    if vertex not in anchored:
        x, y, z = copy.vertex_coordinates(vertex)
        group.add(Polyline([[x, y, z], [x, y, z + 10 * loads[vertex]]]), linecolor=dark, linewidth=1.5)

# 5. after casting and 7. before casting: line width by force
add_net(after.vertices, 3 * gap, 0, "5 after casting", forces=f_after)
add_net(before.xyz, 4 * gap, 0, "7 before casting", forces=f_before)
viewer.show()
```
