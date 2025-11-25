# VenturiLab — Interactive Venturi Effect Simulator

An immersive, physics-driven web experience demonstrating the Venturi effect through real-time simulation, data visualization, and guided explanation. This project blends fluid dynamics, interactive teaching tools, and modern UI design into a single unified learning environment.

---

## Overview

VenturiLab is an interactive physics playground that brings the Venturi effect to life. It simulates how pressure and velocity change when a fluid moves through a constricted tube and illustrates the underlying physics using animated particles, energy bars, manometers, charts, and dynamic interface panels.

The experience combines:

* A live simulation canvas with particle flow
* Adjustable physics controls
* Real-time velocity and pressure readouts
* Interactive charts showing pressure and velocity distributions
* A built-in Venturi calculator
* A deep physics walkthrough with MathJax-rendered equations
* Real-world application examples
* A fully featured quiz system

---

## Features

### High-Fidelity Fluid Simulation

The main canvas animates particles flowing through a Venturi tube, including:

* Velocity-based color shifts
* Directed particle motion reflecting the continuity equation
* Dye injection with fading trails
* A Gaussian constriction to simulate realistic geometry
* Adaptive pressure and velocity calculations that update continuously

### Interactive Control Panel

Users can modify:

* Throat width
* Inlet velocity
* Particle count
* Fluid type (air, water, oil, mercury)

The interface updates in real time with corresponding changes to:

* Velocity readouts
* Pressure readings
* Manometer fluid columns
* Energy conversion bars (kinetic vs. pressure energy)

### Dynamic Charts

Two continuously updated charts illustrate the physics visually:

* Pressure distribution along the tube
* Velocity profile along the tube

Charts redraw at timed intervals to stay synchronized with the simulation.

### Physics Walkthrough

A dedicated section explains the core concepts:

* Mass conservation / continuity equation
* Bernoulli’s principle
* The molecular interpretation of pressure
* A vivid crowd analogy for intuition

Equations are rendered with MathJax for clarity.

### Venturi Calculator

A built-in calculator enables experimentation with:

* Inlet and throat diameters
* Fluid density
* Inlet velocity

It automatically computes:

* Throat velocity
* Pressure drop
* Reynolds number
* Flow regime (laminar vs. turbulent)

### Real-World Application Gallery

A grid of cards shows Venturi physics in action across:

* Aviation
* Medical devices
* Race cars
* Industrial flow measurement
* Everyday spray mechanisms

### Interactive Quiz Engine

A complete quiz module includes:

* Progress tracking
* Instant feedback
* Visual indicators for correct and incorrect answers
* Final score display
* Restart functionality

---

## Tech Stack

* **HTML5 Canvas** for high-performance rendering
* **CSS3** with gradients, glass effects, and neon-inspired accents
* **Vanilla JavaScript** powering the simulation engine, physics logic, UI, charts, and quiz system
* **MathJax** for typeset equations
* **Google Fonts** for distinctive typography

---

## Project Structure

This project is fully self-contained in a single HTML document that includes:

* All layout and content
* Complete CSS styling
* The entire JavaScript simulation and quiz engine
* Canvas elements for charts and animation
* Multi-section educational and interactive content

---

## How to Run

1. Download or clone the project.
2. Open the HTML file in any modern browser (Chrome, Edge, Firefox, Safari).
3. Everything runs client-side—no server, no dependencies, no setup required.

Because the simulation uses animated particles and real-time rendering, performance is best on a modern machine.

---

## Key Physics Concepts Demonstrated

* **Continuity equation:**

  ```
  A1 * v1 = A2 * v2
  ```

* **Bernoulli equation:**

  ```
  P + (1/2) * ρ * v^2 + ρ * g * h = constant
  ```

* Pressure as molecular collision rate

* Velocity–pressure tradeoff

* Throat constriction and energy redistribution

---

## License

© 2025 Accelerate Solutions, LLC.
All rights reserved.
