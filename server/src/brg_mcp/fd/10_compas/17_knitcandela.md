KnitCandela, fd_knitcandela.py: the cable net of the KnitCandela shell (Mexico City, 2018), a tube of closed ring cables and boundary-to-boundary vertical cables between three touchdowns, three leaning arches and the rim, hanging under the concrete.

Sources: Popescu et al., "Structural design, digital fabrication and construction of the cable-net and knitted formwork of the KnitCandela concrete shell", Structures 31, 2021 (https://doi.org/10.1016/j.istruc.2020.02.013); Popescu et al., "KnitCandela", FABRICATE 2020.

From the papers: 6.10 m across, arches 3.50 m wide, arch tops at +2.85 m, the rim at +3.30 m and +4.20 m (Popescu 2021, Fig. 1); radial (three-fold, mirrored) symmetry; a quad net of closed ring cables and boundary-to-boundary vertical cables, the rings for prestress and the verticals carrying the load; one force density per cable, not per segment; the weight of the shell, 5 t on 50 m², 1.0 kN/m², updated as the shape changes.

Inferred, not published: the touchdown radius (1.30 m) and width, the rim radius (1.75 m), the shape of the arch curves between the published levels, 60 vertical cables and 15 rings, and the force densities (3.0 kN/m vertical, 0.5 kN/m ring). The built geometry came from a target surface and a CVXPY fit for the lowest force densities; neither is published.

Result: 6.0 x 5.6 m in plan, 0 to 4.2 m high, 41 m² and 41 kN, cable forces 0.1 to 1.1 kN.

Viewer: the input and the output of the force density method side by side, drawn as meshes whose faces hide the cables behind them, the anchored boundary black (the figures of the KnitCandela form-finding slide of the CAS course). Left, the input: the starting tube, each cable coloured by its force density, 3.0 kN/m for the vertical cables and 0.5 kN/m for the rings. Right, the output: the net under the weight of the shell, each cable coloured by its force.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
from math import cos
from math import pi
from math import radians
from math import sin

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

# 1. dimensions of the built shell (Popescu et al. 2021, Fig. 1): three arches leaning outwards, 6.10 m across and
#    3.50 m wide in plan, their tops at +2.85 m, the rim at +3.30 m above the arches and +4.20 m above the touchdowns
reach, width, arch_top = 6.10 / 2, 3.50 / 2, 2.85
rim_low, rim_high = 3.30, 4.20
touchdown_radius, touchdown_half = 1.30, 20.0  # inferred: the baseplate under each touchdown and its half angle
rim_radius = 1.75  # inferred: radius of the top rim

# 2. net: a tube of 60 vertical cables (20 per third, mirrored as the radially symmetric shell) and 16 rings in between
n_touchdown, n_arch, rings = 4, 16, 16
n = 3 * (n_touchdown + n_arch)


def bottom(k, j):
    """Node j of third k on the bottom boundary: the touchdown at z = 0, then the arch loop to the next touchdown."""
    centre = 270.0 + 120.0 * k  # touchdowns at 270, 30 and 150 degrees, the arches in between
    if j <= n_touchdown:
        angle = radians(centre - touchdown_half + 2 * touchdown_half * j / n_touchdown)
        return [touchdown_radius * cos(angle), touchdown_radius * sin(angle), 0.0]
    s = (j - n_touchdown) / n_arch  # 0 and 1 at the feet of the arch, 0.5 at its top
    feet = radians(60.0 - touchdown_half)  # half the angle between the two feet, seen from the centre
    axis = radians(centre + 60.0)
    chord = touchdown_radius * sin(feet)
    base = touchdown_radius * cos(feet)
    lean = (reach - base) / arch_top  # outward run per metre of rise: the top of the arch reaches 6.10 / 2 in plan
    x = -chord * cos(pi * s) - 2 * (width - chord) * sin(pi * s) * cos(pi * s)  # across the arch
    z = arch_top * sin(pi * s)
    r = base + lean * z  # along the arch axis
    return [r * cos(axis) - x * sin(axis), r * sin(axis) + x * cos(axis), z]


def top(j):
    """Node j on the rim: high above the touchdowns, low above the arches."""
    angle = radians(270.0) + 2 * pi * (j - n_touchdown / 2) / n  # in line with the bottom node j
    z = rim_low + (rim_high - rim_low) * cos(1.5 * (angle - radians(270.0))) ** 2
    return [rim_radius * cos(angle), rim_radius * sin(angle), z]


lower = [bottom(k, j) for k in range(3) for j in range(n_touchdown + n_arch)]
upper = [top(j) for j in range(n)]
xyz = [[*(a + (b - a) * i / rings for a, b in zip(lower[j], upper[j]))] for i in range(rings + 1) for j in range(n)]
faces = [[i * n + j, i * n + (j + 1) % n, (i + 1) * n + (j + 1) % n, (i + 1) * n + j] for i in range(rings) for j in range(n)]
mesh = Mesh.from_vertices_and_faces(xyz, faces)
fixed = list(range(n)) + list(range(rings * n, (rings + 1) * n))

# 3. force densities, one per cable: the vertical cables carry the concrete from boundary to boundary, the closed rings
#    prestress the net (inferred values, kN/m)
q_vertical, q_ring = 3.0, 0.5
edges, forcedensities, cable = [], [], []
for i in range(rings + 1):
    for j in range(n):
        if 0 < i < rings:
            edges.append((i * n + j, i * n + (j + 1) % n))
            forcedensities.append(q_ring)
            cable.append(f"ring {i}")
        if i < rings:
            edges.append((i * n + j, (i + 1) * n + j))
            forcedensities.append(q_vertical)
            cable.append(f"vertical {j}")

# 4. force density method with the shell's weight: 5 t on 50 m², 1.0 kN/m² on the area around every node, five rounds
loads = np.zeros((len(xyz), 3))
for _ in range(5):
    result = fd_numpy(vertices=xyz, fixed=fixed, edges=edges, forcedensities=forcedensities, loads=loads.tolist())
    for vertex, point in zip(mesh.vertices(), result.vertices.tolist()):
        mesh.vertex_attributes(vertex, "xyz", point)
    loads[:, 2] = [-1.0 * mesh.vertex_area(vertex) for vertex in mesh.vertices()]

forces = result.forces.ravel()
print("nodes:", mesh.number_of_vertices(), "edges:", len(edges), "cables:", len(set(cable)), "anchors:", len(fixed))
print("plan:", np.ptp(result.vertices[:, 0]), "x", np.ptp(result.vertices[:, 1]), "m")
print("height range:", result.vertices[:, 2].min(), result.vertices[:, 2].max())
print("surface:", mesh.area(), "m2, weight:", -loads[:, 2].sum(), "kN")
print("force range:", forces.min(), forces.max(), "kN")


def ramp(i):
    """compas Color.from_i, blue low (0) to red high (1), its bright yellow darkened a little so it reads on white."""
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


# 5. the input and the output side by side, as meshes whose faces hide the cables behind them, the anchored boundary black;
#    input, left: the starting tube, each cable coloured by its force density; output, right: the net under the weight of the shell,
#    each cable coloured by its force
segment = {}
for i, (u, v) in enumerate(edges):
    segment[u, v] = segment[v, u] = i
tube = Mesh.from_vertices_and_faces([[x - 7.0, y, z] for x, y, z in xyz], faces)
q = np.array(forcedensities)
viewer = Viewer()
viewer.config.renderer.show_grid = False
viewer.renderer.view = "ortho"  # parallel projection: both nets seen from the same direction
viewer.renderer.camera.target = [-3.5, 0.0, 2.0]
viewer.renderer.camera.position = [-3.5, -8.43, 3.08]
for name, net, value in (("input", tube, (q - q.min()) / np.ptp(q)), ("output", mesh, (forces - forces.min()) / np.ptp(forces))):
    edgecolor = {edge: ramp(value[segment[edge]]) if edge in segment else Color.black() for edge in net.edges()}
    viewer.scene.add(net, name=name, facecolor=Color.grey().lightened(85), edgecolor=edgecolor, linewidth=3)
viewer.show()
```
