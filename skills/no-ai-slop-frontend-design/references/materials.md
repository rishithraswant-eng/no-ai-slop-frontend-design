# Materials, depth and motion

Choose the least complex rendering that communicates the intended property.

## Image direction

Write an asset brief with subject, action, lens or viewpoint, light direction, surface response, surrounding context, clear area for copy and required crops. For example, photograph a ceramic speaker from slightly above, with grazing light from the left revealing tiny pits in the glaze. Keep the contact shadow visible and leave the right third quiet. For portrait, reframe around the controls. Render readable UI text separately.

Use appropriate source sizes and intrinsic dimensions. Use picture sources for different compositions and srcset with sizes for resolution choices. Load the main visible image promptly. Check the fallback with media unavailable.

## Surface construction

Decide which plane receives light. A broad soft shadow indicates separation, a tight darker contact edge anchors the object. Match direction across photography and CSS. Clip grain to the intended material and inspect at actual pixel density. For embossed lettering pair a narrow light edge with an opposing dark edge. Remove the treatment when it softens functional labels.

## Interactive objects

Prototype the poster first. Use real geometry for viewpoints that reveal new information. In a Three.js physically based workflow, mark color textures as sRGB and leave roughness, normal and metalness maps as data. Use an environment for reflections. Check normals and scale before increasing light intensity. Inspect metal highlights and shadow detail on the output display.

Defer the renderer until needed. Size the canvas to its container, constrain pixel ratio on expensive scenes, render on demand for static objects, pause offscreen work and dispose resources on unmount. Test repeated navigation, unavailable WebGL and a stalled asset request. Keep the poster and accessible controls usable throughout.

## Motion

Describe the change the user needs to perceive. Keep an expanding row anchored to its trigger. Preserve focus during transitions. Prefer transform and opacity for visual movement where appropriate. Interrupt a transition halfway and check the resulting state. Under reduced motion, present the destination directly. Compare frame timing and transfer size with the effect disabled before keeping expensive decoration.
