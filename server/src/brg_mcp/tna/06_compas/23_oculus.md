Oculus, tna_oculus.py: a square vault of 10 m on its four corners with an oculus of 2 m x 2 m in the middle, the smallest TNA example with an opening.

The four faces around the centre are removed to make the oculus; unloaded faces close every open boundary and the oculus, the boundaries are relaxed into arches, then horizontal and vertical equilibrium for a rise of 3 m.

Source: `examples/mada/00_tna_basics.py` of https://github.com/petrasvestartas/template_tiling, the warm-up before the MADA vault (`mcp_brg_tna_compas_mada_pavilion`). A ring of supports around an open centre is `mcp_brg_tna_compas_holes`.

Tested with `compas 2.16.0`, `compas_tna 0.9.0`, `compas_viewer 2.0.2`.

```python
from compas.colors import Color
from compas_tna.diagrams import ForceDiagram
from compas_tna.diagrams import FormDiagram
from compas_tna.equilibrium import horizontal_nodal
from compas_tna.equilibrium import relax_boundary_openings
from compas_tna.equilibrium import vertical_from_zmax
from compas_viewer import Viewer

SPAN = 10.0
CELLS = 10
ZMAX = 3.0

# pattern: a square grid
form = FormDiagram.from_meshgrid(dx=SPAN, nx=CELLS)

# supports: the four corners
corners = list(form.vertices_where(vertex_degree=2))
form.vertices_attribute("is_support", True, keys=corners)

# opening: the four faces around the centre removed, an oculus 2 x 2 m
for face in list(form.faces()):
    x, y, _ = form.face_centroid(face)
    if abs(x - SPAN / 2) < SPAN / CELLS and abs(y - SPAN / 2) < SPAN / CELLS:
        form.delete_face(face)
form.remove_unused_vertices()

# relax: the unsupported boundaries curve inward to carry the thrust to the corners
form.edges_attribute("q", 10.0, keys=form.edges_on_boundary())
relax_boundary_openings(form, corners)

# boundaries: unloaded faces close every open boundary and the oculus
form.update_boundaries()

# force diagram: the dual of the form
force = ForceDiagram.from_formdiagram(form)

# bounds: no form edge shorter than 10 % of a cell
form.edges_attribute("lmin", 0.1 * SPAN / CELLS, keys=list(form.edges_where(_is_edge=True)))

# horizontal equilibrium: every form edge parallel to its force edge
horizontal_nodal(form, force, kmax=500)

# vertical equilibrium: the force scale that lifts the crown to ZMAX
form, scale = vertical_from_zmax(form, ZMAX)

# view: thrust network, its plan and the force diagram beside it
viewer = Viewer()
viewer.renderer.camera.target = [1.25 * SPAN, SPAN / 2, 0.0]
viewer.renderer.camera.position = [1.25 * SPAN, -2.0 * SPAN, 1.6 * SPAN]
plan = form.copy()
plan.vertices_attribute("z", 0.0)
viewer.scene.add(form, name="thrust network", show_faces=False, linecolor=Color.black())
viewer.scene.add(plan, name="form diagram", show_faces=False, linecolor=Color.grey())
viewer.scene.add(force.translated([1.5 * SPAN, 0, 0]), name="force diagram", show_faces=False, linecolor=Color.blue())
viewer.show()
```
