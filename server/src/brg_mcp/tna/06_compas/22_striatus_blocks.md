Striatus blocks, tna_striatus_blocks.py: the 16 deck blocks and 37 balustrade blocks of the Striatus bridge rebuilt on the thrust network of `mcp_brg_tna_compas_striatus_bridge`.

Bhooshan et al. 2022 cut the deck into blocks on the form-found surface: each block is a patch of faces of the design mesh, thickened along the surface normals to its extrados and intrados, its side faces running along the normals so that the joints stand perpendicular to the thrust (stereotomy, Figs. 5 and 6). The script repeats the TNA of the Striatus bridge example, so it is one file, then does the same on its thrust network: the 16 printed deck blocks of the model as built (64 faces each), thickened by the deck's depth as built, and the same blocks cut from the deck's middle surface as built for comparison. The joints follow the normals and are not planarised, unlike the printed blocks. The 37 balustrade blocks stand on the free edges of the deck, staggered against the deck blocks: 53 printed blocks in all, as in the papers. Each is lofted through its cross sections as built and carried onto the thrust network by the rigid motion of the deck around each section, so its joints stay planar.

Source: `examples/striatus/02_blocks.py` of https://github.com/petrasvestartas/template_tiling, with the data of the deck as built in `data/templates/striatus/striatus_form_diagram.json` of the same repository. Bhooshan et al., "The Striatus bridge: computational design and robotic fabrication of an unreinforced, 3D-concrete-printed, masonry arch bridge", Architecture, Structures and Construction 2, 2022.

Result: the rebuilt deck blocks are 0.135 m RMS (0.36 m at most) from the blocks as built, the balustrade blocks 0.128 m RMS (0.27 m at most); joints planar to 0.1 mm; the thrust network stays inside the deck as built at 55 % of its nodes.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_viewer 2.0.2`, `scipy 1.18.1`.

```python
import json
from urllib.request import urlopen

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Line
from compas.geometry import Translation
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import vertical_from_q
from compas_viewer import Viewer
from scipy.optimize import minimize_scalar

URL = "https://raw.githubusercontent.com/petrasvestartas/template_tiling/main/data/templates/striatus/striatus_form_diagram.json"
data = json.load(urlopen(URL))
built = np.array(data["vertices"])                    # the deck's middle surface as built, in metres

# 1. pattern: the deck blocks' quads in plan
form = FormDiagram.from_vertices_and_faces(built.tolist(), data["faces"])

# 2. loads: the deck's own weight from its thickness, the balustrade blocks as point loads on the open edges, in kN
for vertex, t in zip(form.vertices(), data["thickness"]):
    form.vertex_attribute(vertex, "t", t)
for vertex, load in data["balustrade_loads"].items():
    form.vertex_attribute(int(vertex), "pz", load)

# 3. supports: the five arm ends on the steel footings, at their height as built
for vertex in data["supports"]:
    form.vertex_attribute(vertex, "is_support", True)
form.update_boundaries()
edges = list(form.edges_where(_is_edge=True))

# 4. horizontal equilibrium: the dual force diagram, the form diagram allowed to move a little (alpha 95)
force = ForceDiagram.from_formdiagram(form)
for edge in edges:
    form.edge_attribute(edge, "lmin", 0.3 * form.edge_length(edge))
for _ in range(60):
    horizontal_nodal(form, force, alpha=95, kmax=200)
angle = max(form.edges_attribute("_a", keys=edges))
moved = np.linalg.norm(np.array(form.vertices_attributes("xy")) - built[:, :2], axis=1)

# 5. vertical equilibrium: self-weight on the horizontal forces, the force scale fitted to the deck as built
free = [vertex for vertex in form.vertices() if not form.vertex_attribute(vertex, "is_support")]


def deviation(log_scale):
    vertical_from_q(form, scale=np.exp(log_scale), density=data["density"], kmax=300, tol=1e-6)
    z = np.array(form.vertices_attribute("z", keys=free))
    return np.sqrt(np.mean((z - built[free, 2]) ** 2))


fit = minimize_scalar(deviation, bounds=(np.log(0.1), np.log(100.0)), method="bounded")
rms = deviation(fit.x)
force.attributes["scale"] = scale = float(np.exp(fit.x))
z = np.array(form.vertices_attribute("z", keys=free))
print(f"1. TNA: largest angle form / force {angle:.2f} deg, plan moved {moved.max():.2f} m at most")
print(f"   force scale {scale:.2f}, {rms:.3f} m RMS ({np.abs(z - built[free, 2]).max():.2f} m at most) from the deck as built")
print(f"   crown {z.max():.2f} m, as built {built[:, 2].max():.2f} m; reactions {sum(form.vertices_attribute('_rz', keys=data['supports'])):.0f} kN")

# Step 2: the deck and balustrade blocks rebuilt from the thrust network
faces = data["faces"]
depth = np.array(data["depth"])

# 1. the thrust surface: step 1's thrust network, its support corners at their height as built
thrust = built.copy()
for vertex in form.vertices():
    thrust[vertex] = form.vertex_coordinates(vertex)


def normals(points):
    """Unit vertex normals of the deck surface through these points."""
    surface = Mesh.from_vertices_and_faces(points.tolist(), faces)
    return np.array([surface.vertex_normal(vertex) for vertex in surface.vertices()])


# 2. extrados and intrados: the surface moved half the depth up and down along its normals
def envelope(points):
    n = normals(points)
    return points + 0.5 * depth[:, None] * n, points - 0.5 * depth[:, None] * n


def block(top, bottom, patch):
    """One closed block: extrados and intrados of a patch of faces, side faces along the normals on its outline.
    Returns the block and its outline on the extrados and the intrados, as pairs of points."""
    used = sorted({vertex for face in patch for vertex in faces[face]})
    index = {vertex: i for i, vertex in enumerate(used)}
    count = len(used)
    vertices = [top[v].tolist() for v in used] + [bottom[v].tolist() for v in used]
    polygons = [[index[v] for v in faces[face]] for face in patch]
    polygons += [[count + index[v] for v in reversed(faces[face])] for face in patch]
    halfedges = {(a, b) for face in patch for a, b in zip(faces[face], faces[face][1:] + faces[face][:1])}
    outline = []
    for a, b in halfedges:
        if (b, a) not in halfedges:  # on the outline of the patch: a joint with the next block or a free edge
            polygons.append([index[b], index[a], count + index[a], count + index[b]])
            outline += [(top[a], top[b]), (bottom[a], bottom[b])]
    return Mesh.from_vertices_and_faces(vertices, polygons), outline


top, bottom = envelope(thrust)
built_top, built_bottom = envelope(built)
rebuilt = [block(top, bottom, patch) for patch in data["blocks"]]
as_built = [block(built_top, built_bottom, patch) for patch in data["blocks"]]

# 3. balustrades: 37 printed blocks on the free edges, staggered against the deck blocks. Each is lofted through its
# cross sections as built, from one planar end joint to the other (3 or 4 segments of the model as built, so 4 or 5
# sections). On the thrust surface every section moves with the deck around it: the rigid motion (rotation and translation) that best maps the
# deck nodes within eight rings of the joint's node as built onto the thrust network, so a joint stays planar and the
# two blocks that share it stay closed.
joints = {int(v): np.array(points) for v, points in data["balustrades"]["joints"].items()}
deck = Mesh.from_vertices_and_faces(built.tolist(), faces)


def motion(vertex, rings=8):
    """Rotation and translation of the deck patch around a node, from the deck as built to the thrust network."""
    near = {vertex}
    for _ in range(rings):
        near |= {u for w in near for u in deck.vertex_neighbors(w)}
    a, b = built[sorted(near)], thrust[sorted(near)]
    u, _, vt = np.linalg.svd((a - a.mean(axis=0)).T @ (b - b.mean(axis=0)))
    rotation = vt.T @ np.diag([1, 1, np.sign(np.linalg.det(vt.T @ u.T))]) @ u.T
    return rotation, b.mean(axis=0) - rotation @ a.mean(axis=0)


def matched(outlines):
    """Joint outlines with the same number of points: each sampled at the corners of all, by length along it."""
    if len({len(p) for p in outlines}) == 1:
        return outlines
    closed = [np.vstack([p, p[:1]]) for p in outlines]
    lengths = [np.r_[0, np.cumsum(np.linalg.norm(np.diff(c, axis=0), axis=1))] for c in closed]
    lengths = [s / s[-1] for s in lengths]
    u = np.unique(np.round(np.hstack([s[:-1] for s in lengths]), 6))
    return [np.array([np.interp(u, s, c[:, k]) for k in range(3)]).T for c, s in zip(closed, lengths)]


def balustrade(sections):
    """One printed balustrade block: its cross sections lofted with quads, capped with its two end joints."""
    rings = matched(sections)
    count = len(rings[0])
    polygons = []
    for r in range(len(rings) - 1):
        a, b = r * count, (r + 1) * count
        polygons += [[a + i, a + (i + 1) % count, b + (i + 1) % count, b + i] for i in range(count)]
    polygons += [list(range(count))[::-1], list(range((len(rings) - 1) * count, len(rings) * count))]
    return Mesh.from_vertices_and_faces(np.vstack(rings).tolist(), polygons)


moved = {}
for vertex, points in joints.items():
    rotation, translation = motion(vertex)
    moved[vertex] = points @ rotation.T + translation
chains = data["balustrades"]["blocks"]
rebuilt_balustrades = [balustrade([moved[v] for v in chain]) for chain in chains]
built_balustrades = [balustrade([joints[v] for v in chain]) for chain in chains]


def flatness(meshes):
    """Largest distance of a joint corner to the plane of its joint, over all balustrade blocks, in mm."""
    joint_faces = [np.array(m.face_coordinates(f)) for m in meshes for f in list(m.faces())[-2:]]
    corners = [p - p.mean(axis=0) for p in joint_faces]
    return 1000 * max(np.abs(c @ np.linalg.svd(c)[2][2]).max() for c in corners)


# 4. checks: distance of every rebuilt block corner to the block as built, flat joints, the thrust inside the deck
gap = np.linalg.norm(np.vstack([top - built_top, bottom - built_bottom]), axis=1)
offset = np.abs(np.einsum("ij,ij->i", thrust - built, normals(built)))
inside = offset <= 0.5 * depth + 1e-9
corners = np.vstack([np.array(m.vertices_attributes("xyz")) - np.array(n.vertices_attributes("xyz")) for m, n in zip(rebuilt_balustrades, built_balustrades)])
gap_b = np.linalg.norm(corners, axis=1)
interior = [v for v in range(len(built)) if v not in set(data["supports"])]
print(f"2. blocks: {len(rebuilt)} deck blocks, {sum(m.number_of_faces() for m, _ in rebuilt)} faces")
print(f"   rebuilt from the thrust network: {np.sqrt(np.mean(gap ** 2)):.3f} m RMS ({gap.max():.2f} m at most) from the blocks as built")
print(f"   {len(chains)} balustrade blocks: {np.sqrt(np.mean(gap_b ** 2)):.3f} m RMS ({gap_b.max():.2f} m at most) from the balustrades as built")
print(f"   joints planar to {flatness(rebuilt_balustrades):.1f} mm, as built {flatness(built_balustrades):.1f} mm")
print(f"   thrust network inside the deck as built at {100 * inside[interior].mean():.0f} % of its nodes")

# viewer: the blocks as built above, the blocks rebuilt from the thrust network below, with the thrust network
# coloured by its horizontal force

force_edges = list(force.ordered_edges(form))
forces = [scale * force.edge_length(edge) for edge in force_edges]
low, high = min(forces), np.percentile(forces, 99)


def ramp(i):
    i = min(1.0, i)
    return Color.from_i(i).darkened(30 * max(0.0, 1.0 - abs(i - 0.75) / 0.2))


box = form.aabb()
shift = Translation.from_vector([0, 0, -(box.zsize + 3.5)])  # the rebuilt blocks under the blocks as built
viewer = Viewer()
viewer.config.renderer.show_grid = False
middle = [box.xmin + box.xsize / 2, box.ymin + box.ysize / 2, box.zmin - 1.0]
viewer.renderer.camera.target = middle
viewer.renderer.camera.position = [middle[0] + 0.3 * box.xsize, middle[1] - 1.05 * box.xsize, middle[2] + 0.6 * box.xsize]
above = viewer.scene.add_group(name="blocks as built")
below = viewer.scene.add_group(name="blocks from the thrust network")

for group, blocks, move in ((above, as_built, Translation()), (below, rebuilt, shift)):
    for mesh, outline in blocks:
        group.add(mesh.transformed(move), facecolor=Color.grey().lightened(70), show_lines=False, opacity=0.6)
        for a, b in outline:
            group.add(Line(a, b).transformed(move), linecolor=Color.grey().darkened(40), linewidth=2)
for group, blocks, move in ((above, built_balustrades, Translation()), (below, rebuilt_balustrades, shift)):
    for mesh in blocks:
        group.add(mesh.transformed(move), facecolor=Color.grey().lightened(50), linecolor=Color.grey().darkened(40), show_lines=False, opacity=0.6)
        for f in list(mesh.faces())[-2:]:  # the two joints of every balustrade block
            points = mesh.face_coordinates(f)
            for a, b in zip(points, points[1:] + points[:1]):
                group.add(Line(a, b).transformed(move), linecolor=Color.grey().darkened(40), linewidth=2)
for (u, v), h in zip(edges, forces):
    a, b = form.edge_coordinates((u, v))
    below.add(Line(a, b).transformed(shift), linecolor=ramp((h - low) / (high - low)), linewidth=2)
viewer.show()
```
