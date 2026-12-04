Saddle to dome, fd_saddle_to_dome.py: the diagonal net of `mcp_brg_fd_compas_diagonal_net` with q_edge : q_interior = 5 : 1, under a growing vertical load on every free node, from a saddle to a dome.

Source: Linkwitz, "Force density method", in Adriaenssens, Block, Veenendaal, Williams (eds.), Shell Structures for Architecture, Routledge 2014, ch. 6, Fig. 6.7. The script is `examples/fd/02_loads.py` of https://github.com/petrasvestartas/template_tiling; the net of the first script is repeated here, so it is one file.

Topology and loads: the same diagonal net on four corners, two of them 5 m high, boundary cables q = 5 and the net q = 1. Every free node gets the same load p_z: 0, 0.1, 0.2 and 0.5, one linear solve per load.

Result: without load the net is a saddle (anticlastic); as the load grows it bulges into a dome (synclastic), its top from 5.00 m to 5.59 m and 10.21 m, the largest force from 8.05 to 13.61. The load points up: read upside down, the hanging net becomes a compression shell. Edges coloured by force on the scale of their own net (blue low, red high), supports blue.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
from compas.colors import Color
from compas.geometry import Line
from compas.geometry import Point
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

n = 16                                                   # lattice steps per side, even
size = 10.0
height = 5.0

# net: the nodes of a square lattice with i + j even, joined along the diagonals, a boundary cable on every side
nodes = [(i, j) for i in range(n + 1) for j in range(n + 1) if (i + j) % 2 == 0]
index = {node: k for k, node in enumerate(nodes)}
corners = [(0, 0), (n, 0), (n, n), (0, n)]
vertices = [[i * size / n, j * size / n, height if (i, j) in [(0, 0), (n, n)] else 0.0] for i, j in nodes]
fixed = [index[corner] for corner in corners]
edges, on_boundary = [], []
for i, j in nodes:
    for di, dj in [(1, 1), (1, -1)]:
        if (i + di, j + dj) in index:
            edges.append((index[(i, j)], index[(i + di, j + dj)]))
            on_boundary.append(False)
    for di, dj in [(2, 0), (0, 2)]:
        if (i + di, j + dj) in index and (j in (0, n) if dj == 0 else i in (0, n)):
            edges.append((index[(i, j)], index[(i + di, j + dj)]))
            on_boundary.append(True)

loads_z = [0.0, 0.1, 0.2, 0.5]                          # p_z on every free node, Fig. 6.7

# equilibrium: one linear solve per load, the force densities of the 5 : 1 net
q = [5.0 if boundary else 1.0 for boundary in on_boundary]
results = []
for p_z in loads_z:
    loads = [[0.0, 0.0, 0.0 if u in fixed else p_z] for u in range(len(vertices))]
    result = fd_numpy(vertices=vertices, fixed=fixed, edges=edges, forcedensities=q, loads=loads)
    results.append(result)
    z = result.vertices[:, 2]
    print(f"p_z = {p_z:g}   z {z.min():.2f} to {z.max():.2f}   forces {result.forces.min():.2f} to {result.forces.max():.2f}")


def ramp(i):
    """compas Color.from_i, blue low to red high, its bright yellow darkened a little so it reads on white."""
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


# viewer: the nets side by side, each edge coloured by its force on the scale of its own net (blue low, red high)
gap = 1.35 * size
viewer = Viewer()
viewer.renderer.camera.fov = 14
viewer.renderer.camera.target = [1.5 * gap + size / 2, size / 2, height / 2]
viewer.renderer.camera.position = [1.5 * gap + size / 2 + 1.1 * size, -10.5 * size, 6.8 * size]
for k, result in enumerate(results):
    group = viewer.scene.add_group(name=f"p_z = {loads_z[k]:g}")
    xyz = [[x + k * gap, y, z] for x, y, z in result.vertices.tolist()]
    forces = result.forces.ravel()
    for (u, v), force in zip(edges, forces):
        color = ramp((force - forces.min()) / (forces.max() - forces.min()))
        group.add(Line(xyz[u], xyz[v]), linecolor=color, linewidth=3)
    for u in fixed:
        group.add(Point(*xyz[u]), pointcolor=Color.from_hex("#2a6fdb"), pointsize=18)
    box = [[k * gap, 0, 0], [k * gap + size, 0, 0], [k * gap + size, size, 0], [k * gap, size, 0]]
    for a, b in zip(box, box[1:] + box[:1]):
        group.add(Line(a, b), linecolor=Color.grey().lightened(50), linewidth=1)
viewer.show()
```
