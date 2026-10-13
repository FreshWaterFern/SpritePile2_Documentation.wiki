# Raise/Lower

The Raise/Lower tool pushes existing voxels up or down through the layer stack. It is a quick way to turn a flat shape into a hill, a bump, a pillar or a crater without drawing every layer by hand.

Default shortcut: **T**

# Basics

1. Select the layer (or layers) that contain the voxels you want to raise or lower.
2. Pick the tool from the toolbar or press **T**.
3. Hold **Control** and scroll the mouse wheel to set the radius (0 to 64 cells). The outline of the radius is drawn around the cursor in the currently selected color.
4. **Left-click** on the canvas to set the center of the effect, then **drag away** from that point while holding the button. The further you drag from the center, the taller the raise (or the deeper the lower) becomes. The distance is measured in cells and translates into layers.
5. Release the mouse button to finish the stroke.

Only cells that already have a voxel on the selected layer are affected. Empty cells are skipped, so the tool never adds material outside the shape you drew.

# Raise vs Lower

The same tool button handles both directions. With Raise/Lower already selected, **click the tool button (or press T) again** to switch between Raise and Lower. The icon in the toolbar changes to show which mode is active.

- **Raise** copies each voxel to the layers above it.
- **Lower** copies each voxel to the layers below it.

The copied voxels keep the color of the voxel they came from, so a multi-colored layer becomes a multi-colored column.

# Advanced

- **Falloff.** Cells near the center of the circle are pushed the full height, and the effect eases off towards the edge of the radius. A radius of 0 affects only the clicked cell. A larger radius gives a smoother, rounder mound.
- **Multiple layers.** If several layers are selected, every selected layer is raised or lowered in the same stroke.
- **Canvas limits.** Voxels stop at the top or bottom layer of the canvas. If you need more room, use Resize Canvas first.
- **Symmetry.** The tool respects the canvas symmetry settings, so a raise on one side is mirrored on the other.
- **Strokes only grow.** Dragging back towards the center does not remove voxels that were already added during the stroke. If you overshoot, release the button and use Undo (**Control+Z**). Each stroke is a single undo step.
- **Centre stays put.** The center of the effect is where you first clicked. Moving the mouse during the stroke only changes the height, it does not move the circle.

# Tips

- Draw the outline of a hill on one layer, select that layer, then raise it with a large radius for a quick terrain mound.
- Lower a single cell with radius 0 to drill a hole straight down through a solid block.
- For hard-edged pillars use radius 0 or 1; for soft slopes use a radius close to the size of the shape.