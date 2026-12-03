HiLo roof, fd_hilo_roof.py: the cable-net formwork of the NEST HiLo roof (ETH Zurich, 2021), five funnel patches between five supports on two levels, hanging under the wet concrete.

Sources: Méndez Echenagucia et al., "A cable-net and fabric formwork system for the construction of concrete shells", Structures 18, 2019 (https://doi.org/10.1016/j.istruc.2018.10.004); Veenendaal et al., "Structural design of the flexibly formed, mesh-reinforced concrete sandwich shell roof of NEST HiLo", JIASS 58(1), 2017; Block et al., "NEST HiLo", JIASS 58(1), 2017.

From the papers: the plan of the net and its spine, the three singular nodes, the five support arcs and the anchor frame are traced from the final prestress plan (Méndez Echenagucia 2019, Fig. 6); 16 x 9 m in plan; five patches, each a funnel to its support with radial and ring cables (Fig. 5); the two supports at the back on the mezzanine level; the boundary rising as cos² from each support to the high points (Veenendaal 2017, eq. 1); the force densities interpolated from eleven values, rings from the value at the support to 19.6 kN/m at the spine and radial cables between the values at the two high points, read from the colour scale of Veenendaal 2017, Fig. 8 (1.9 to 19.6 kN/m, about 1 kN/m precision); concrete at 24 kN/m³.

Inferred, not published: the mezzanine level (+2.8 m) and the height of the high points (+5.5 m), the sharpness 1 of the boundary curves, the 3 cm wet concrete layer, and the segment counts. The built net (953 nodes, 2015 cables, 957 faces, 94 anchors) got its forces from a best fit to a target surface that is not published; this net has 926 nodes, 1580 cables and 835 faces, and its forces come from the eleven interpolated force densities.

Result: 16.0 x 8.4 m, 114 kN of wet concrete, cable forces 0.2 to 19.7 kN (the paper bounds the perimeter forces to 4-50 kN).

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
from math import pi
from math import sin

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Line
from compas.geometry import Point
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

# 1. plan: points traced on Méndez Echenagucia et al. 2019, Fig. 6 (pixels, y down), scaled so the anchor frame is 16 m wide
scale = 16.0 / 1257


def plan(x, y):
    return [(x - 125) * scale, (757 - y) * scale]


S_L, S_C, S_R = plan(500, 390), plan(778, 288), plan(1052, 365)  # the three singular nodes where the spine meets
TL, TOP, TR, BR, BL = plan(128, 103), plan(778, 97), plan(1375, 98), plan(1150, 715), plan(443, 750)  # spine ends, the high points

# 2. supports: five touchdown arcs, the two at the back on the mezzanine level
arcs = {
    "B": [plan(857, 615), plan(815, 607), plan(780, 625)],
    "L": [plan(207, 530), plan(234, 490), plan(210, 450)],
    "T1": [plan(480, 143), plan(520, 172), plan(558, 143)],
    "T2": [plan(990, 143), plan(1027, 172), plan(1068, 143)],
    "R": [plan(1310, 385), plan(1298, 412), plan(1312, 440)],
}
level = {"B": 0.0, "L": 0.0, "R": 0.0, "T1": 2.8, "T2": 2.8}
h = 5.5  # height of the five high points of the boundary

# 3. patches: five funnels, each between its support arc, the boundary on both sides and the spine (Fig. 5), with the
#    number of segments along every spine part, and the force densities read from Veenendaal et al. 2017, Fig. 8
spine = {("TL", "S_L"): 8, ("S_L", "S_C"): 6, ("S_C", "TOP"): 4, ("S_C", "S_R"): 6, ("S_R", "TR"): 7, ("S_R", "BR"): 6, ("S_L", "BL"): 6}
points = {"S_L": S_L, "S_C": S_C, "S_R": S_R, "TL": TL, "TOP": TOP, "TR": TR, "BR": BR, "BL": BL}
q11 = 19.6  # rings at the spine
q = {"BL": 4.5, "BR": 15.5, "TR": 6.0, "TOP": 14.0, "TL": 3.0}  # q1 q2 q3 q4 q5, radial cables at the high points
patches = [
    # support, spine from end a to end b, boundary from a to the arc, boundary from the arc to b, rings, ring q at the support
    ("B", ["BR", "S_R", "S_C", "S_L", "BL"], [BR, plan(1083, 677), plan(947, 667)], [plan(700, 700), plan(620, 707), BL], 13, 1.9),
    ("L", ["BL", "S_L", "TL"], [BL, plan(220, 757), plan(125, 690), plan(125, 605)], [plan(125, 380), TL], 9, 9.0),
    ("T1", ["TL", "S_L", "S_C", "TOP"], [TL, plan(420, 97)], [plan(630, 97), TOP], 8, 8.0),
    ("T2", ["TOP", "S_C", "S_R", "TR"], [TOP, plan(955, 97)], [plan(1100, 97), TR], 8, 9.0),
    ("R", ["TR", "S_R", "BR"], [TR, plan(1382, 170), plan(1382, 330)], 
     [plan(1382, 480), plan(1382, 555), plan(1300, 642), plan(1230, 648), BR], 9, 15.0),
]


def divide(polyline, n):
    """n + 1 points at equal distances along a polyline."""
    polyline = np.array(polyline, dtype=float)
    lengths = np.r_[0, np.cumsum(np.linalg.norm(np.diff(polyline, axis=0), axis=1))]
    t = np.linspace(0, lengths[-1], n + 1)
    return np.c_[np.interp(t, lengths, polyline[:, 0]), np.interp(t, lengths, polyline[:, 1])]


def arc(a, b, c, n):
    """n + 1 points on the circle through a, b and c, from a to c."""
    a, b, c = (np.array(p, dtype=float) for p in (a, b, c))
    d = 2 * (a[0] * (b[1] - c[1]) + b[0] * (c[1] - a[1]) + c[0] * (a[1] - b[1]))
    center = np.array([
        (a @ a * (b[1] - c[1]) + b @ b * (c[1] - a[1]) + c @ c * (a[1] - b[1])) / d,
        (a @ a * (c[0] - b[0]) + b @ b * (a[0] - c[0]) + c @ c * (b[0] - a[0])) / d,
    ])
    angles = [np.arctan2(*(p - center)[::-1]) for p in (a, b, c)]
    start, middle, end = np.unwrap(angles)
    t = np.linspace(start, end, n + 1)
    radius = np.linalg.norm(a - center)
    return center + radius * np.c_[np.cos(t), np.sin(t)]


def height(t, low, sharpness=1.0):
    """Veenendaal et al. 2017, eq. 1: the boundary rises as cos² from a support (t = 0) to a high point (t = 1)."""
    t = (sharpness * t + t) / (sharpness * t + 1)
    return low + (h - low) * sin(pi / 2 * t) ** 2


# 4. net: a Coons grid per patch, rows from the support arc (v = 0) to the spine (v = 1), welded where patches meet
key_of_xy, xyz, fixed, faces, ring_q, radial_q = {}, [], set(), [], {}, {}


def vertex(x, y, z, anchor):
    key = (round(x, 4), round(y, 4))
    if key not in key_of_xy:
        key_of_xy[key] = len(xyz)
        xyz.append([x, y, z])
    if anchor:
        fixed.add(key_of_xy[key])
    return key_of_xy[key]


for support, names, side_a, side_b, nc, q_support in patches:
    parts = [divide([points[u], points[v]], spine.get((u, v)) or spine[(v, u)]) for u, v in zip(names, names[1:])]
    C = np.vstack([parts[0]] + [part[1:] for part in parts[1:]])
    nr = len(C) - 1
    A = arc(*arcs[support], nr)
    B = divide([A[0], *side_a[::-1]], nc)  # from the arc start to end a
    D = divide([A[-1], *side_b], nc)  # from the arc end to end b
    grid = {}
    for i in range(nr + 1):
        u = i / nr
        for j in range(nc + 1):
            v = j / nc
            x, y = (1 - v) * A[i] + v * C[i] + (1 - u) * B[j] + u * D[j] - ((1 - u) * (1 - v) * A[0] + u * (1 - v) * A[-1] + (1 - u) * v * C[0] + u * v * C[-1])
            anchor = j == 0 or ((i == 0 or i == nr) and j < nc)
            z = level[support] if j == 0 else height(j / nc, level[support]) if anchor else 0.5 * (level[support] + h)
            if j == nc and i in (0, nr):
                anchor, z = True, h
            grid[i, j] = vertex(x, y, z, anchor)
    qa, qb = q[names[0]], q[names[-1]]
    for i in range(nr):
        for j in range(nc):
            faces.append([grid[i, j], grid[i + 1, j], grid[i + 1, j + 1], grid[i, j + 1]])
    for i in range(nr + 1):
        for j in range(nc + 1):
            if i < nr:  # ring: from q at the support to q11 at the spine
                ring_q[frozenset((grid[i, j], grid[i + 1, j]))] = q_support + (q11 - q_support) * j / nc
            if j < nc:  # radial: from q at end a to q at end b
                radial_q[frozenset((grid[i, j], grid[i, j + 1]))] = qa + (qb - qa) * i / nr

mesh = Mesh.from_vertices_and_faces(xyz, faces)
edges = [(u, v) for u, v in mesh.edges() if not (u in fixed and v in fixed)]
forcedensities = [ring_q.get(frozenset(edge)) or radial_q[frozenset(edge)] for edge in edges]

# 5. force density method with the wet concrete: 3 cm at 24 kN/m³ on the area around every node, five rounds
loads = np.zeros((len(xyz), 3))
for _ in range(5):
    result = fd_numpy(vertices=xyz, fixed=sorted(fixed), edges=edges, forcedensities=forcedensities, loads=loads.tolist())
    for vertex_, point in zip(mesh.vertices(), result.vertices.tolist()):
        mesh.vertex_attributes(vertex_, "xyz", point)
    loads[:, 2] = [-0.03 * 24.0 * mesh.vertex_area(vertex_) for vertex_ in mesh.vertices()]

forces = result.forces.ravel()
print("nodes:", mesh.number_of_vertices(), "edges:", len(edges), "faces:", mesh.number_of_faces(), "anchors:", len(fixed))
print("plan:", np.ptp(result.vertices[:, 0]), "x", np.ptp(result.vertices[:, 1]), "m")
print("height range:", result.vertices[:, 2].min(), result.vertices[:, 2].max())
print("wet concrete:", -loads[:, 2].sum(), "kN")
print("force range:", forces.min(), forces.max(), "kN")


def ramp(i):
    """compas Color.from_i, blue low to red high, its bright yellow darkened a little so it reads on white."""
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


viewer = Viewer()
viewer.renderer.camera.target = [8.0, 4.2, 2.0]
viewer.renderer.camera.position = [-4.0, -14.0, 13.0]
net = viewer.scene.add_group(name="cable net")
for (u, v), force in zip(edges, forces):
    net.add(Line(result.vertices[u], result.vertices[v]), linecolor=ramp((force - forces.min()) / (forces.max() - forces.min())), linewidth=3)
anchors = viewer.scene.add_group(name="anchors")
for u in fixed:
    anchors.add(Point(*result.vertices[u]), pointcolor=Color.black(), pointsize=8)
viewer.show()
```
