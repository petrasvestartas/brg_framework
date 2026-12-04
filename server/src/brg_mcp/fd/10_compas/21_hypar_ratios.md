Hypar ratios, fd_hypar_ratios.py: the Hypar of the FormFinder manual (`mcp_brg_fd_compas_hypar_membrane`) solved for four ratios of boundary to net force density: 5:1, 2:1, 1:1 and 1:2.

Source: https://blockresearchgroup.gitbook.io/compas-fofin/examples-basic/tensile-form-active/mechanically-prestressed/hypar. The same topology and steps: a 10 x 10 mesh grid over 10 x 10, the four corners anchored, two opposite corners moved up (5, as in `mcp_brg_fd_compas_hypar_membrane`), the boundary edges scaled into edge cables. The manual scales them by "e.g. 5"; here by 5, 2, 1 and 0.5, as Linkwitz shows on a net with edge cables (Shell Structures for Architecture, 2014, ch. 6, Fig. 6.6).

Result: the stronger the edge cables, the less they are pulled in and the wider the saddle: the middle of a free edge moves in by 1.56 (5:1), 2.52 (2:1), 3.22 (1:1) and 3.78 (1:2); forces 0.56 to 6.93, 0.32 to 3.70, 0.16 to 2.44 and 0.07 to 1.63. Every edge is coloured by its force on the scale of its own net (blue low, red high). The same Hypar under load is `mcp_brg_fd_compas_hypar_loads`.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Translation
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

ratios = [5.0, 2.0, 1.0, 0.5]  # q of the boundary edges : q of the net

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
middle = next(vertex for vertex in mesh.vertices() if mesh.vertex_attributes(vertex, "xy") == [5.0, 0.0])  # middle of a free edge

# 5. and 6. scale the force densities of the boundary edges, one ratio at a time, and find the equilibrium
results = []
for ratio in ratios:
    q = [ratio if mesh.is_edge_on_boundary(edge) else 1.0 for edge in edges]
    result = fd_numpy(
        vertices=mesh.vertices_attributes("xyz"),
        fixed=[index[vertex] for vertex in anchors],
        edges=[(index[u], index[v]) for u, v in edges],
        forcedensities=q,
    )
    results.append(result)
    forces = result.forces.ravel()
    print(f"boundary q : net q = {ratio:g} : 1   free edge pulled in by {result.vertices[index[middle], 1]:.2f}   forces {forces.min():.2f} to {forces.max():.2f}")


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
    viewer.scene.add(net, name=f"{ratios[k]:g} : 1", facecolor=Color.grey().lightened(80), edgecolor=edgecolor, linewidth=3, show_points=False)
viewer.show()
```
