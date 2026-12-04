Hypar loads, fd_hypar_loads.py: the Hypar of the FormFinder manual with q x 5 on its edge cables, under a growing upward load on every free node, from a saddle to a dome.

Source: https://blockresearchgroup.gitbook.io/compas-fofin/examples-basic/tensile-form-active/mechanically-prestressed/hypar, steps 1 to 6 (`mcp_brg_fd_compas_hypar_membrane`), then the load p_z = 0, 0.1, 0.2 and 0.5 on every free node, one solve per load, as in Linkwitz (Shell Structures for Architecture, 2014, ch. 6, Fig. 6.7).

Result: without load the net is the hypar, a saddle (anticlastic); as the load grows it bulges into a dome (synclastic): the centre rises from 2.50 to 3.89, 5.29 and 9.47, the largest force from 6.93 to 12.09. The load points up: read upside down, the net becomes a compression shell.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Translation
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

loads_z = [0.0, 0.1, 0.2, 0.5]  # the same upward load on every free node

# 1. create a mesh grid: 10 x 10 faces over 10 x 10, as in step 1 of the FormFinder Hypar
mesh = Mesh.from_meshgrid(dx=10, nx=10)
index = mesh.vertex_index()
edges = list(mesh.edges())

# 2. identify anchors: the corners
anchors = list(mesh.vertices_where(vertex_degree=2))

# 3. move nodes: two opposite corners up in Z
for vertex in anchors:
    if mesh.vertex_attribute(vertex, "x") == mesh.vertex_attribute(vertex, "y"):
        mesh.vertex_attribute(vertex, "z", 5.0)
centre = next(vertex for vertex in mesh.vertices() if mesh.vertex_attributes(vertex, "xy") == [5.0, 5.0])

# 5. scale force densities: the boundary edges become edge cables, q x 5
q = [5.0 if mesh.is_edge_on_boundary(edge) else 1.0 for edge in edges]

# 6. force density method, one load at a time: from the hypar (no load) to a dome
results = []
for p_z in loads_z:
    result = fd_numpy(
        vertices=mesh.vertices_attributes("xyz"),
        fixed=[index[vertex] for vertex in anchors],
        edges=[(index[u], index[v]) for u, v in edges],
        forcedensities=q,
        loads=[[0.0, 0.0, 0.0 if vertex in anchors else p_z] for vertex in mesh.vertices()],
    )
    results.append(result)
    print(f"p_z = {p_z:g}   centre z = {result.vertices[index[centre], 2]:.2f}   forces {result.forces.min():.2f} to {result.forces.max():.2f}")


def ramp(i):
    """compas Color.from_i, blue low to red high, its bright yellow darkened a little so it reads on white."""
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


# viewer: the four nets side by side, opaque faces, each edge coloured by its force on the scale of its own net
viewer = Viewer()
viewer.config.renderer.show_grid = False
for k, result in enumerate(results):
    net = mesh.copy()
    for vertex in net.vertices():
        net.vertex_attributes(vertex, "xyz", result.vertices[index[vertex]].tolist())
    net.transform(Translation.from_vector([13.5 * k, 0, 0]))
    forces = result.forces.ravel()
    edgecolor = {edge: ramp((force - forces.min()) / (forces.max() - forces.min())) for edge, force in zip(edges, forces)}
    viewer.scene.add(net, name=f"p_z = {loads_z[k]:g}", facecolor=Color.grey().lightened(80), edgecolor=edgecolor, linewidth=3, show_points=False)
viewer.show()
```
