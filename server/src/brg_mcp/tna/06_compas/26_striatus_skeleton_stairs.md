Skeleton stairs, tna_striatus_skeleton_stairs.py: stairs from the skeleton pipeline of `mcp_brg_tna_compas_striatus_topologies`, the feet lifted to different heights in vertical equilibrium, and cut into blocks as in `mcp_brg_tna_compas_striatus_skeleton_bridges`.

In vertical equilibrium the supports of the thrust network need not lie on one level. Here every leaf of the graph
carries its height as its z: TNA keeps those supports where they are and finds the compression-only network between
them for a given crown height. The deck then climbs from one level to another, and the blocks of step 5 get level
treads on every row of faces that rises more than 4 cm, so the slope becomes steps. A lifted foot stands on a plinth
down to the ground, its landing.

- flight: a flight turning through a quarter circle, from the ground to a terrace 1.8 m up.
- Y landing: two arms on the ground, one arm to a terrace 1.8 m up.
- X spiral: four arms at 0, 0.6, 1.2 and 1.8 m.
- H split: two feet on the ground, two on a terrace 1.5 m up.
- ring 3 terraces: three legs at 0, 0.9 and 1.8 m around an opening.
- star spiral: six arms climbing by 0.4 m, from 0 to 2.0 m.

The script carries the functions of the topologies and bridges examples, so it is one file.

Source: `examples/striatus/06_skeleton_stairs.py` of https://github.com/petrasvestartas/template_tiling. Form finding and stereotomy after Bhooshan et al., "The Striatus bridge", Architecture, Structures and Construction 2, 2022, Figs. 9 and 10.

Result: flight 6 deck blocks, 23 treads, 12 balustrade blocks; Y landing 13, 48, 24; X spiral 17, 64, 32; H split 13, 64, 32; ring 3 terraces 18, 83, 42; star spiral 25, 96, 48; largest angle between form and force edges 1.25°; a footing under every foot, the lifted ones on plinths down to the ground.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_skeleton 2.0.1`, `compas_viewer 2.0.2`.

```python
import math

import numpy as np
from compas.colors import Color
from compas.datastructures import Mesh
from compas.geometry import Line
from compas.geometry import Translation
from compas_skeleton.datastructures import Skeleton
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import relax_boundary_openings
from compas_tna.equilibrium import vertical_from_zmax
from compas_viewer import Viewer


def polar(radius, angle):
    return [radius * math.cos(math.radians(angle)), radius * math.sin(math.radians(angle)), 0]


def ring(corners, legs):
    """A closed loop of lines through the corners, and a leg from every corner outward, `legs` times as far out."""
    loop = [Line(corners[i], corners[(i + 1) % len(corners)]) for i in range(len(corners))]
    return loop + [Line(p, [legs * p[0], legs * p[1], 0]) for p in corners]


def split(lines, length=1.5):
    """Every line cut into segments of about `length`, so that the pattern has rows of even size along the walkway."""
    segments = []
    for line in lines:
        count = max(1, round(line.length / length))
        points = [line.point_at(i / count) for i in range(count + 1)]
        segments += [Line(a, b) for a, b in zip(points, points[1:])]
    return segments


def thrust_network(lines, zmax=2.2):
    """compas_skeleton pattern of the graph, then TNA as in step 3. Returns the skeleton, form, force and scale. The
    height of every foot is the z of its leaf of the graph (0 on the ground), and `zmax` the height of the crown."""
    plan = [Line([*line.start[:2], 0], [*line.end[:2], 0]) for line in lines]
    skeleton = Skeleton(split(plan))
    skeleton.node_width = 0.9
    skeleton.leaf_angle = 0
    skeleton.density = 2
    ends = [p for line in lines for p in (line.start, line.end)]
    feet = [np.array(p) for p in ends if sum(np.allclose(p[:2], q[:2]) for q in ends) == 1]  # the leaves of the graph
    form = FormDiagram.from_mesh(skeleton.pattern)
    for vertex in form.vertices():
        form.vertex_attribute(vertex, "t", 0.16)
    for vertex in form.vertices_on_boundary():
        xy = np.array(form.vertex_coordinates(vertex)[:2])
        distance, foot = min((np.linalg.norm(foot[:2] - xy), k) for k, foot in enumerate(feet))
        if distance < 1.05:
            form.vertex_attributes(vertex, ["is_support", "z"], [True, feet[foot][2]])
    form.update_boundaries()
    # free edges as stiff cables (20 times the force density inside), so they relax to smooth, shallow arcs and the
    # quads stay even
    for edge in form.edges_where(_is_edge=True):
        if sum(1 for f in form.edge_faces(edge) if f is not None and form.face_attribute(f, "_is_loaded")) == 1:
            form.edge_attribute(edge, "q", 20.0)
    relax_boundary_openings(form, list(form.vertices_where(is_support=True)))
    for edge in form.edges():
        form.edge_attribute(edge, "q", 1.0)
    force = ForceDiagram.from_formdiagram(form)
    for edge in form.edges_where(_is_edge=True):
        form.edge_attribute(edge, "lmin", 0.3 * form.edge_length(edge))
    for _ in range(40):
        horizontal_nodal(form, force, alpha=95, kmax=200)
    form, scale = vertical_from_zmax(form, zmax, density=15.0, kmax=300)
    return skeleton, form, force, scale


DEPTH = 0.16
SECTION = np.array([[0.0, -0.08], [0.35, -0.08], [0.0, 1.0], [-0.14, 1.0], [-0.1, 0.5], [0.0, 0.08]])  # out of the deck, up, in metres: wide at the foot, leaning in
ROWS = 4  # rows of faces per deck block, about 1.5 m
NODE_ROWS = 2  # rows of faces of every line at a branch in the block of the branch


def surface(skeleton, form, lines):
    """The thrust network as a mesh of the pattern's faces, and the deck block of every face.

    compas_skeleton builds a coarse mesh of two quads per segment of a line, one on each side of it, and subdivides it
    twice, so every quad becomes a grid of 4 x 4 faces with rows straight across the walkway. Following the subdivision
    back gives every face its line and its row along that line. The first NODE_ROWS rows of every line at a branch are
    the block of that branch, a polygon with straight sides, like the pentagons of Striatus; the rows in between are
    split evenly into blocks of about ROWS rows, each one straight across the walkway."""
    coarse, pattern = skeleton.mesh, skeleton.pattern
    lines = [Line([*line.start[:2], 0], [*line.end[:2], 0]) for line in lines]  # the graph in plan
    # 1. every face of the pattern: its coarse face and its centre in the (u, v) square of that face
    cells = [(f, [(0, 0), (1, 0), (1, 1), (0, 1)]) for f in coarse.faces()]
    for _ in range(skeleton.density):  # the order in which mesh.subdivided adds the faces
        cells = [(f, [np.mean([c[i - 1], c[i]], axis=0), c[i], np.mean([c[i], c[(i + 1) % len(c)]], axis=0), np.mean(c, axis=0)]) for f, c in cells for i in range(len(c))]
    cell = dict(zip(sorted(pattern.faces()), cells))
    # 2. every line of the graph: its points, its rows and whether its ends are branches
    ends = [p for line in lines for p in (line.start, line.end)]
    branch = [[sum(np.allclose(p, q) for q in ends) > 2 for p in (line.start, line.end)] for line in lines]
    nodes = {key: np.array(skeleton.graph.node_coordinates(key)) for key in skeleton.graph.nodes()}

    def place(face):  # line and row of a face of the pattern
        f, c = cell[face]
        vertices = coarse.face_vertices(f)
        i = next(i for i in range(4) if coarse.vertex_attribute(vertices[i], "node") is not None and coarse.vertex_attribute(vertices[(i + 1) % 4], "node") is not None)
        corner = [(0, 0), (1, 0), (1, 1), (0, 1)]
        p, q = np.array(corner[i], float), np.array(corner[(i + 1) % 4], float)
        s = (np.mean(c, axis=0) - p) @ (q - p)  # 0 at the first spine node of the coarse face, 1 at the second
        x = nodes[coarse.vertex_attribute(vertices[i], "node")] * (1 - s) + nodes[coarse.vertex_attribute(vertices[(i + 1) % 4], "node")] * s
        for k, line in enumerate(lines):
            start, end = np.array(line.start), np.array(line.end)
            t = (x - start) @ (end - start) / ((end - start) @ (end - start))
            if -1e-6 < t < 1 + 1e-6 and np.linalg.norm(start + t * (end - start) - x) < 1e-6:
                rows = 4 * max(1, round(line.length / 1.5))
                return k, min(int(t * rows), rows - 1), rows

    def block(face):
        k, r, rows = place(face)
        if branch[k][0] and r < NODE_ROWS:
            return ("node", tuple(np.round(lines[k].start, 3)))
        if branch[k][1] and r >= rows - NODE_ROWS:
            return ("node", tuple(np.round(lines[k].end, 3)))
        lo, hi = NODE_ROWS * branch[k][0], rows - NODE_ROWS * branch[k][1]
        count = max(1, round((hi - lo) / ROWS))
        return ("line", k, (r - lo) * count // (hi - lo))

    # 3. the mesh of the loaded faces of the form diagram, with the corners of the feet that the form diagram leaves
    # out put back at the height of their foot, so that every foot is a straight edge
    loaded = [face for face in form.faces() if form.face_attribute(face, "_is_loaded")]
    origin = {}
    for face in loaded:
        vertices = set(form.face_vertices(face))
        origin[face] = next(f for f in pattern.vertex_faces(next(iter(vertices))) if vertices <= set(pattern.face_vertices(f)))
    keys = sorted({v for face in loaded for v in pattern.face_vertices(origin[face])})
    index = {vertex: i for i, vertex in enumerate(keys)}
    xyz = [
        form.vertex_coordinates(v) if form.has_vertex(v) else pattern.vertex_coordinates(v)[:2] + [form.vertex_attribute(next(w for w in pattern.vertex_neighbors(v) if form.has_vertex(w)), "z")]
        for v in keys
    ]
    mesh = Mesh.from_vertices_and_faces(xyz, [[index[v] for v in pattern.face_vertices(origin[f])] for f in loaded])
    supports = {index[v] for v in keys if not form.has_vertex(v) or form.vertex_attribute(v, "is_support")}
    rows = [place(origin[face])[:2] for face in loaded]
    return mesh, [block(origin[face]) for face in loaded], supports, rows


def solid(faces, upper, lower):
    """A closed mesh between two copies of a patch of faces: `upper` and `lower` give each vertex its two points."""
    used = sorted({v for face in faces for v in face})
    index = {v: i for i, v in enumerate(used)}
    count = len(used)
    polygons = [[index[v] for v in face] for face in faces] + [[count + index[v] for v in reversed(face)] for face in faces]
    halfedges = {(a, b) for face in faces for a, b in zip(face, face[1:] + face[:1])}
    polygons += [[index[b], index[a], count + index[a], count + index[b]] for a, b in halfedges if (b, a) not in halfedges]
    return Mesh.from_vertices_and_faces([list(upper[v]) for v in used] + [list(lower[v]) for v in used], polygons)


def deck_blocks(mesh, owner):
    """One closed block per patch of faces: the patch thickened by DEPTH along the vertex normals."""
    points = np.array(mesh.vertices_attributes("xyz"))
    normals = np.array([mesh.vertex_normal(v) for v in mesh.vertices()])
    top, bottom = points + 0.5 * DEPTH * normals, points - 0.5 * DEPTH * normals
    patches = sorted(set(owner), key=str)
    return [solid([mesh.face_vertices(f) for f, o in zip(mesh.faces(), owner) if o == patch], top, bottom) for patch in patches]


def treads(mesh, rows, owner, riser=0.04):
    """Steps on a sloping deck: every row of faces across the walkway gets a level tread at the height of its highest
    point on the deck, a block between that level and the top of the deck; a node block that rises less than a step
    becomes one level landing.
    Rows that rise less than `riser` stay as they are."""
    points = np.array(mesh.vertices_attributes("xyz"))
    normals = np.array([mesh.vertex_normal(v) for v in mesh.vertices()])
    top = points + 0.5 * DEPTH * normals
    flat = set()  # node blocks that rise less than a step become level landings
    for node in {o for o in owner if o[0] == "node"}:
        heights = [top[v][2] for f, o in zip(mesh.faces(), owner) if o == node for v in mesh.face_vertices(f)]
        if max(heights) - min(heights) < 0.2:
            flat.add(node)
    rows = [o if o in flat else r for r, o in zip(rows, owner)]
    steps = []
    for row in sorted(set(rows), key=str):
        faces = [mesh.face_vertices(f) for f, r in zip(mesh.faces(), rows) if r == row]
        heights = [top[v][2] for face in faces for v in face]
        if max(heights) - min(heights) < riser:
            continue
        level = top.copy()
        level[:, 2] = max(heights)
        steps.append(solid(faces, level, top))
    return steps


def footings(mesh, supports, reach=0.6, depth=0.3):
    """A plinth under every foot, as the steel footings of Striatus: a box under the edge of the foot, longer than the
    walkway by the balustrades, reaching `reach` out of the deck and down to `depth` below the ground. A lifted foot
    stands on a plinth down to the ground, its landing."""
    points = np.array(mesh.vertices_attributes("xyz"))
    plinths = []
    for loop in mesh.vertices_on_boundaries():
        loop = loop[:-1] if loop[0] == loop[-1] else loop
        if not supports.intersection(loop) or supports.issuperset(loop):
            continue
        k = next(i for i, v in enumerate(loop) if v in supports and loop[i - 1] not in supports)
        loop = loop[k:] + loop[:k]
        runs, run = [], []
        for v in loop:
            if v in supports:
                run.append(v)
            elif run:
                runs.append(run)
                run = []
        runs += [run] if run else []
        for run in runs:
            foot = points[run]
            u = foot[-1] - foot[0]
            u[2] = 0
            u /= np.linalg.norm(u)
            inside = np.mean([points[w] for v in run for w in mesh.vertex_neighbors(v) if w not in supports], axis=0)
            d = foot.mean(axis=0) - inside
            d[2] = 0
            d -= u * (d @ u)
            d /= np.linalg.norm(d)
            a, b = foot[0] - 0.45 * u, foot[-1] + 0.45 * u
            z = foot[:, 2].min()
            corners = [a - 0.3 * d, b - 0.3 * d, b + reach * d, a + reach * d]
            upper = [[p[0], p[1], z] for p in corners]
            lower = [[p[0], p[1], min(z, 0.0) - depth] for p in corners]
            plinths.append(solid([[0, 1, 2, 3]], upper, lower))
    return plinths


def free_edges(mesh, supports):
    """The free edges of the deck as chains of vertices from support to support, or closed loops around openings."""
    chains = []
    for loop in mesh.vertices_on_boundaries():
        loop = loop[:-1] if loop[0] == loop[-1] else loop
        if not supports.intersection(loop):
            chains.append(loop + loop[:1])
            continue
        k = next(i for i, v in enumerate(loop) if v in supports and loop[i - 1] not in supports)
        loop = loop[k:] + loop[:k]
        chain = []
        for i, v in enumerate(loop + loop[:1]):
            if v in supports:
                if len(chain) > 1:
                    chains.append(chain + [v])
                chain = []
            else:
                chain = chain or [loop[i - 1]]
                chain.append(v)
    return chains


def balustrade_blocks(mesh, chain, owner):
    """The wall on one free edge: a plumb section at every vertex, its tangent averaged over four edges, one side out
    of the deck for the whole edge, cut halfway between the deck joints along it so that the joints are staggered,
    every block lofted through its sections."""
    points = np.array(mesh.vertices_attributes("xyz"))
    closed = chain[0] == chain[-1]
    n = len(chain)
    along = []
    for i in range(n):
        j, k = (i - 2, i + 2) if closed else (max(i - 2, 0), min(i + 2, n - 1))
        along.append(points[chain[k % (n - 1) if closed else k]] - points[chain[j % (n - 1) if closed else j]])
    frames = []
    for t in along:  # the walls stand plumb, as on Striatus
        t = t / np.linalg.norm(t)
        z = np.array([0.0, 0.0, 1.0]) - t * t[2]
        z /= np.linalg.norm(z)
        frames.append((np.cross(z, t), z))
    inner = [np.mean([mesh.face_centroid(f) for f in mesh.vertex_faces(v)], axis=0) for v in chain]
    side = 1.0 if sum(out @ (points[v] - c) for (out, _), v, c in zip(frames, chain, inner)) > 0 else -1.0
    frames = [(side * out, z) for out, z in frames]
    sections = [[points[v] + x * out + y * z for x, y in SECTION] for v, (out, z) in zip(chain, frames)]
    # the deck block along every edge of the chain, and the joints where it changes
    face_of = {}
    for f, block in zip(mesh.faces(), owner):
        for a, b in mesh.face_halfedges(f):
            face_of[a, b] = face_of[b, a] = block
    blocks = [face_of[a, b] for a, b in zip(chain, chain[1:])]
    joints = [0] + [i for i in range(1, len(blocks)) if blocks[i] != blocks[i - 1]] + [len(blocks)]
    cuts = sorted({0, n - 1} | {(a + b) // 2 for a, b in zip(joints, joints[1:]) if 0 < (a + b) // 2 < n - 1})
    cuts = [c for i, c in enumerate(cuts) if i == 0 or c == n - 1 or c - cuts[i - 1] >= 2]
    if len(cuts) > 2 and cuts[-1] - cuts[-2] < 2:
        cuts.pop(-2)
    walls = []
    for start, end in zip(cuts, cuts[1:]):
        rings = sections[start : end + 1]
        count = len(SECTION)
        polygons = []
        for r in range(len(rings) - 1):
            p, q = r * count, (r + 1) * count
            polygons += [[p + i, p + (i + 1) % count, q + (i + 1) % count, q + i] for i in range(count)]
        polygons += [list(range(count))[::-1], list(range((len(rings) - 1) * count, len(rings) * count))]
        walls.append(Mesh.from_vertices_and_faces([p.tolist() for ring in rings for p in ring], polygons))
    return walls


def materialise(skeleton, form, lines, steps=False):
    """Deck, balustrade, footing and tread blocks of one thrust network, and its tension ties as lines on the ground."""
    mesh, owner, supports, rows = surface(skeleton, form, lines)
    return {
        "deck": deck_blocks(mesh, owner),
        "balustrades": [block for chain in free_edges(mesh, supports) for block in balustrade_blocks(mesh, chain, owner)],
        "footings": footings(mesh, supports),
        "treads": treads(mesh, rows, owner) if steps else [],
        "ties": [Line([*line.start[:2], 0.0], [*line.end[:2], 0.0]) for line in lines],
    }


def show(bridges, spacing=22.0, columns=3, view=None):
    """The bridges on a grid in compas_viewer: blocks in grey, darker for the balustrades and footings, their
    joints outlined, the tension ties as thin black lines on the ground. `view` is an optional camera target and
    position."""
    viewer = Viewer()
    viewer.config.renderer.show_grid = False
    for k, (name, parts) in enumerate(bridges.items()):
        move = Translation.from_vector([spacing * (k % columns), -spacing * (k // columns), 0])
        group = viewer.scene.add_group(name=name)
        for key, shade in (("deck", 70), ("treads", 80), ("balustrades", 45), ("footings", 10)):
            for block in parts[key]:
                group.add(block.transformed(move), facecolor=Color.grey().lightened(shade), show_lines=False)
                for edge in block.edges():
                    faces = block.edge_faces(edge)
                    if None not in faces and abs(np.dot(block.face_normal(faces[0]), block.face_normal(faces[1]))) < 0.5:
                        group.add(Line(*block.edge_coordinates(edge)).transformed(move), linecolor=Color.grey().darkened(50), linewidth=1)
        for tie in parts["ties"]:
            group.add(tie.transformed(move), linecolor=Color.black(), linewidth=2)
    rows = (len(bridges) + columns - 1) // columns
    middle = [spacing * (columns - 1) / 2, -spacing * (rows - 1) / 2, 0]
    target, position = view or (middle, [middle[0], middle[1] - 2.5 * spacing, 2.5 * spacing])
    viewer.renderer.camera.target = target
    viewer.renderer.camera.position = position
    viewer.show()


def leg(angle, length, height, start=(0, 0)):
    """A line in plan from `start` out at `angle`, its leaf at `height`."""
    end = [start[0] + length * math.cos(math.radians(angle)), start[1] + length * math.sin(math.radians(angle)), height]
    return Line([start[0], start[1], 0], end)


# 1. the stair graphs: (lines with the height of every foot as the z of its leaf, height of the crown), in metres
corners = [polar(3.5, a) for a in (90, 210, 330)]
arc = [polar(6, a) for a in range(-90, 1, 30)]  # a turning flight in plan, its upper end on the terrace
arc[-1][2] = 1.8
stairs = {
    "flight": ([Line(a, b) for a, b in zip(arc[:-1], arc[1:])], 2.1),
    "Y landing": ([leg(90, 6, 1.8), leg(210, 6, 0), leg(330, 6, 0)], 2.4),
    "X spiral": ([leg(45 + 90 * k, 6, 0.6 * k) for k in range(4)], 2.5),
    "H split": ([Line([-3, 0, 0], [3, 0, 0])] + [Line([3 * s, 0, 0], [6 * s, 4 * t, 0.75 * (1 + s)]) for s in (-1, 1) for t in (-1, 1)], 2.3),
    "ring 3 terraces": (ring(corners, 2.2)[:3] + [Line(p, [2.2 * p[0], 2.2 * p[1], 0.9 * k]) for k, p in enumerate(corners)], 2.5),
    "star spiral": ([leg(60 * k, 6, 0.4 * k) for k in range(6)], 2.7),
}

# 2. thrust networks with the feet at their heights, then the blocks of step 5 with treads
results = {name: thrust_network(lines, zmax) for name, (lines, zmax) in stairs.items()}
built = {name: materialise(skeleton, form, stairs[name][0], steps=True) for name, (skeleton, form, force, scale) in results.items()}
for name, (skeleton, form, force, scale) in results.items():
    edges = list(form.edges_where(_is_edge=True))
    parts = built[name]
    print(
        f"6. {name}: largest angle {max(form.edges_attribute('_a', keys=edges)):.2f} deg, {len(parts['deck'])} deck blocks, {len(parts['treads'])} treads, {len(parts['balustrades'])} balustrade blocks, {len(parts['footings'])} footings"
    )

# viewer: the six stairs on a grid, as the bridges of step 5
show(built)
```
