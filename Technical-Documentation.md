This section provides an in-depth look at the internal architecture of Geonoise. It is intended for developers, contributors, and advanced users who wish to understand how the system operates behind the scenes or extend it with new functionalities, scenes or mathematical tools.

## Overview
Geonoise is implemented entirely in Python and relies heavily on the [Taichi](https://docs.taichi-lang.org/) library for visualization, GPU-accelerated computation, and interactive graphical interfaces. Taichi serves as the backbone for window creation, canvas rendering, and GUI elements, enabling efficient execution of computationally intensive geometric operations that run in real time.

The project is organized around a Scene-based architecture. Every example in Geonoise is represented as a scene, implemented as a class that extends a shared `Scene` base class. Each scene defines its own initialization, update, and render logic. Taichi is used internally for the rendering loop, drawing primitives, canvas manipulation, and GUI handling. A lightweight wrapper around Taichi hides boilerplate and offers direct access to these components.

Geonoise includes a custom-built library that implements 2D Geometric Algebra (GA) primitives and operations, forming the mathematical core of the project. This library provides multivectors, rotors, fundamental algebraic products, and a range of geometric transformations used throughout the scenes. While the current focus is on 2D GA, the architecture is intentionally designed to be extensible. Support for additional algebras such as projective and conformal models is planned for future iterations.

## Example Scene
**Description:**  
This example scene illustrates the standard structure of a Geonoise scene. Users can implement custom logic for initialization and updating according to their needs. In this example, the scene creates a GUI panel and a multivector field for visualization. All Geometric Algebra computations are encapsulated within the noise generation class, while the scene itself focuses primarily on handling display, interaction, and update logic.


```python
from core.scene import Scene
from core.event import EventListener

from scenes.multivector_field.noise import MultivectorField
from scenes.multivector_field.panel import Panel


class ExampleScene(Scene, EventListener):
    def __init__(self, scene_file: str):
        super().__init__(scene_file)

    def setup(self):
        # Used to initialize the scene components. In this example, we instantiate the GUI panel and create the multivector field.
        self._panel = Panel(self._window.gui)
        self._multivector_field = MultivectorField(self._window.width, self._window.height)

    def run(self):
        # Logic that should be updated every frame.
        while self._window.running:
            self._window.canvas.set_image(self.noise.image)
            self._panel.update()
            self._panel.render()
            self._window.update()
```

For a detailed look at the noise generation logic, which is fairly extensive, see the [noise.py](https://github.com/victorlbauer/Geonoise/blob/main/src/scenes/multivector_field/noise.py) module.