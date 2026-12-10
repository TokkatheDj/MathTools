# Math Tools

An interactive math tools web app for students, inspired by [Big Ideas Math](https://www.bigideasmath.com). Built with React, Vite, TypeScript, and Tailwind CSS.

**[Live Demo →](https://tokkathedj.github.io/MathTools/)**

| Light | Dark |
|---|---|
| ![Math Tools Dashboard](screenshots/ss-home.png) | ![Math Tools Dashboard Dark](screenshots/ss-home-dark.png) |

## Tools

### Algebra Tiles
Drag positive and negative unit, x, and x² tiles onto a board to model algebraic expressions and equations. Toggle equation mode to work with two sides, and remove zero pairs with one click.

| Light | Dark |
|---|---|
| ![Algebra Tiles](screenshots/ss-algebra.png) | ![Algebra Tiles Dark](screenshots/ss-algebra-dark.png) |

### Balance Scale
Add weights to either side of a scale and watch it tilt in real time. Supports numeric weights (1, 2, 5, 10) and an unknown x. With x on the scale it shows the equation and solves it — x on either side or both, with fractions and negatives (`x + 2 = 5` gives x = 3, `2x = 5` gives x = 5/2), and it says so when every x works or none does.

| Light | Dark |
|---|---|
| ![Balance Scale](screenshots/ss-balance.png) | ![Balance Scale Dark](screenshots/ss-balance-dark.png) |

### Desmos Graphing Calculator
Full Desmos graphing calculator embedded directly — graph equations, explore functions, and adjust settings interactively.

![Desmos Graphing](screenshots/ss-graphing.png)

### Desmos Geometry Tool
Full Desmos geometry tool embedded — draw points, lines, circles, polygons, and geometric constructions.

![Desmos Geometry](screenshots/ss-geometry.png)

### Fraction Models
Visualize fractions as SVG pie circles or bar models. Adjust numerator and denominator with steppers, switch between views, and enable compare mode to see two fractions side by side with a `<`, `=`, or `>` result.

| Light | Dark |
|---|---|
| ![Fraction Models](screenshots/ss-fractions.png) | ![Fraction Models Dark](screenshots/ss-fractions-dark.png) |

### Slope & Lines
Drag two points on a coordinate grid (or move them with the arrow keys) and watch the rise and run, the slope as a reduced fraction, and the line's equation in slope-intercept and point-slope form update live. Vertical lines show an undefined slope. A challenge mode asks for a line with a given slope through a given point and checks the answer. The maths lives in `slope-math.ts` with 17 tests.

| Light | Dark |
|---|---|
| ![Slope & Lines](screenshots/ss-slope.png) | ![Slope & Lines Dark](screenshots/ss-slope-dark.png) |

### Number Line
An interactive SVG number line with draggable markers. Add multiple markers, zoom in and out, and see each marker's value update live as you drag.

| Light | Dark |
|---|---|
| ![Number Line](screenshots/ss-numberline.png) | ![Number Line Dark](screenshots/ss-numberline-dark.png) |

### Place Value
Enter any number up to 999,999 and decompose it into color-coded block stacks for each place (ones through hundred-thousands). Adjust individual columns with + / − buttons.

| Light | Dark |
|---|---|
| ![Place Value](screenshots/ss-placevalue.png) | ![Place Value Dark](screenshots/ss-placevalue-dark.png) |

### Probability Tools
Simulate coin flips, dice rolls, and a configurable spinner. Run single trials or batch runs (×10, ×50, ×100). Results display in a live frequency bar chart with percentages.

| Light | Dark |
|---|---|
| ![Probability Tools](screenshots/ss-probability.png) | ![Probability Tools Dark](screenshots/ss-probability-dark.png) |

### Scientific Calculator
Full scientific calculator with trig (sin, cos, tan), logarithms (log, ln), exponents, square roots, factorials, π, e, and memory (M+, MR, MC). Toggle between DEG and RAD mode.

| Light | Dark |
|---|---|
| ![Scientific Calculator](screenshots/ss-calculator.png) | ![Scientific Calculator Dark](screenshots/ss-calculator-dark.png) |

### Unit Converter
Convert length, weight, temperature, volume, speed and area — metric and US customary — and see the value in every other unit of that kind at once. Conversion factors are the exact definitions (1 in = 0.0254 m, 1 lb = 453.592 g, 1 US gal = 3.78541 L).

| Light | Dark |
|---|---|
| ![Unit Converter](screenshots/ss-units.png) | ![Unit Converter Dark](screenshots/ss-units-dark.png) |

## Dark Mode

Every tool supports a full dark mode. Click the sun/moon icon in the top-right corner of any page to toggle it. Your preference is saved to `localStorage` and automatically applied on return visits. On first load, the app respects your system's `prefers-color-scheme` setting.

| Light | Dark |
|---|---|
| ![Home Light](screenshots/ss-home.png) | ![Home Dark](screenshots/ss-home-dark.png) |
| ![Calculator Light](screenshots/ss-calculator.png) | ![Calculator Dark](screenshots/ss-calculator-dark.png) |

## Tech Stack

| | |
|---|---|
| Framework | React 19 + Vite 8 |
| Language | TypeScript |
| Styling | Tailwind CSS 3 |
| Routing | React Router 7 (hash-based) |
| Drag & Drop | @dnd-kit/core |
| Charts | Recharts |
| Math Engine | mathjs |

## Getting Started

> **Note:** `npm install` must be run on a local drive — Google Drive's filesystem cannot handle npm's concurrent writes.

### Option A — Run `setup.bat` (Windows)

Double-click `setup.bat`. It copies the project to `C:\Users\<you>\projects\MathTools` and runs `npm install` automatically.

### Option B — Manual

```bash
# Clone or copy to a local directory
git clone https://github.com/TokkatheDj/MathTools.git
cd MathTools

npm install
npm run dev
```

Open [http://localhost:5174](http://localhost:5174).

### Tests

```bash
npm test
```

86 tests: Slope & Lines (reduced slopes, intercepts, tidy equations, challenge checking), the Balance Scale's solver (x on either side, fractions, negatives, every-x and no-x cases), the Scientific Calculator's engine (log is base 10, ln, √, and degree-mode trig over a whole expression, e.g. sin(30+60) = 1), the Number Line, Place Value, Algebra Tiles expressions, Probability, Fraction Models comparison, and the Unit Converter (the conversions students check by hand come out exact).

### Build for production

```bash
npm run build
```

The `dist/` folder can be opened as a static site directly from the filesystem (hash routing means no server is required).
