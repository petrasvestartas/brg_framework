Wave interpolated, fd_wave_interpolated.py: the Wave of the FormFinder manual (`mcp_brg_fd_compas_wave`) with three sets of force densities: uniform, the ridge and valley edge loops q x 10 of the manual, and q interpolated from five values.

Source: https://blockresearchgroup.gitbook.io/compas-fofin/examples-basic/tensile-form-active/mechanically-prestressed/wave. The same topology: a 20 x 20 mesh grid over 10 x 10, five anchors with equal spacing on the sides x = 0 and x = 10, every second one moved up to 2.644. The interpolated force densities follow the HiLo roof, whose net was steered by a few values interpolated over the whole net (Veenendaal, Bakker, Block, J. IASS 58(1), 2017, Fig. 8): here five values, 10 and 1 at the corners in turn and 0.3 in the centre, spread over all edges by inverse distance weighting.

Result: the same anchors, three roofs. Uniform q (step 4 of the manual) gives no clear ridges and valleys, forces 0.04 to 1.46; the edge loops q x 10 (step 5) give the wave, forces 0.21 to 6.70; the interpolated q tilts the net towards the stiff corners, forces 0.15 to 10.40.

Tested with `compas 2.16.0`, `compas_fd 0.5.4`, `compas_viewer 2.0.2`.

```python
import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Translation
from compas_fd.solvers import fd_numpy
from compas_viewer import Viewer

# 1. create a mesh grid: 20 x 20 faces over 10 x 10, as in step 1 of the FormFinder Wave
mesh = Mesh.from_meshgrid(dx=10, nx=20)
index = mesh.vertex_index()
edges = list(mesh.edges())

# 2. identify anchors: five nodes with equal spacing on the two sides x = 0 and x = 10
anchors = [
    vertex
    for vertex in mesh.vertices()
    if mesh.is_vertex_on_boundary(vertex) and mesh.vertex_attribute(vertex, "x") in (0, 10) and mesh.vertex_attribute(vertex, "y") in (0, 2.5, 5, 7.5, 10)
]

# 3. move nodes: every second anchor up in Z, the height of the FormFinder session file
for vertex in anchors:
    if mesh.vertex_attribute(vertex, "y") in (2.5, 7.5):
        mesh.vertex_attribute(vertex, "z", 2.644)

# force densities, three ways:
# - uniform: q = 1 everywhere (step 4 of the Wave);
# - edge loops: the five edge loops between opposite anchors q x 10 (step 5 of the Wave);
# - interpolated: five values, at the four corners and the centre, spread over all edges by inverse distance weighting,
#   as the force densities of the HiLo net were interpolated from a few values (Veenendaal et al. 2017, Fig. 8)
controls = np.array([[0.0, 0.0], [10.0, 0.0], [10.0, 10.0], [0.0, 10.0], [5.0, 5.0]])
values = np.array([10.0, 1.0, 10.0, 1.0, 0.3])
midpoints = np.array([mesh.edge_midpoint(edge)[:2] for edge in edges])
distance = np.linalg.norm(midpoints[:, None, :] - controls[None, :, :], axis=2) + 1e-9
interpolated = (values / distance**2).sum(axis=1) / (1.0 / distance**2).sum(axis=1)
on_loop = [mesh.vertex_attribute(u, "y") == mesh.vertex_attribute(v, "y") and mesh.vertex_attribute(u, "y") in (0, 2.5, 5, 7.5, 10) for u, v in edges]
variants = {
    "uniform q": [1.0] * len(edges),
    "edge loops q x 10": [10.0 if loop else 1.0 for loop in on_loop],
    "interpolated q": interpolated.tolist(),
}

# 4. to 6. force density method, once per variant
results = []
for name, q in variants.items():
    result = fd_numpy(
        vertices=mesh.vertices_attributes("xyz"),
        fixed=[index[vertex] for vertex in anchors],
        edges=[(index[u], index[v]) for u, v in edges],
        forcedensities=q,
    )
    results.append(result)
    z = result.vertices[:, 2]
    print(f"{name}: z {z.min():.2f} to {z.max():.2f}, forces {result.forces.min():.2f} to {result.forces.max():.2f}")


def ramp(i):
    """compas Color.from_i, blue low to red high, its bright yellow darkened a little so it reads on white."""
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


# viewer: the three nets side by side, opaque faces, each edge coloured by its force on the scale of its own net
viewer = Viewer()
viewer.config.renderer.show_grid = False
for k, (name, result) in enumerate(zip(variants, results)):
    net = mesh.copy()
    for vertex in net.vertices():
        net.vertex_attributes(vertex, "xyz", result.vertices[index[vertex]].tolist())
    net.transform(Translation.from_vector([13.5 * k, 0, 0]))
    forces = result.forces.ravel()
    edgecolor = {edge: ramp((force - forces.min()) / (forces.max() - forces.min())) for edge, force in zip(edges, forces)}
    viewer.scene.add(net, name=name, facecolor=Color.grey().lightened(80), edgecolor=edgecolor, linewidth=3, show_points=False)
viewer.show()
```
