# EQLudus

EQLudus is an interactive algebra sandbox for practicing how to solve equations. Move terms across the equals sign, choose an operation, and get immediate feedback when a move changes the equation.

The current app is the standalone file [`VEQ_commented_1.html`](VEQ_commented_1.html). It runs in a modern browser and does not require a build step, package installation, or server.

## Run

Open `VEQ_commented_1.html` in a modern browser. To run it from VS Code, open the file and use **Open with Live Server** if that extension is installed, or open the HTML file directly in your browser.

The page starts with `3 = 4/x`, with `x` as the target variable. Choose **New/Edit Equation** to enter another equation and select the variable to solve for. The editor accepts slash fractions such as `4/x` and LaTeX fractions such as `\frac{4}{x}`.

## Using the Sandbox

Click a term to select it. Shift-click additional terms to select multiple terms. Drag a selected term to the opposite side of the equation, choose an operation while still dragging, then release it:

| Key | Action |
| --- | --- |
| `Q` | Multiply both sides by the dragged term |
| `W` | Add the dragged term to both sides |
| `E` | Subtract the dragged term from both sides |
| `R` | Rewrite the selected term |
| `S` | Simplify or expand |
| `D` | Toggle fraction layout |
| `F` | Simplify fractions |
| `A` | Combine selected terms |
| `Z` | Remove parentheses around a selected group |

The toolbar also displays these shortcuts and provides brief explanations on hover or keyboard focus. Press Enter in an equation or rewrite input to confirm it.

## Themes and Appearance

Use the theme menu in the upper-right corner to choose between **Midnight**, **Chalkboard**, **Ocean Glass**, **Paper & Ink**, and **Apple**. Apple is the startup theme. The interface uses the native Apple system font when available and falls back to the platform's system font elsewhere.

The equation box and target-variable display corner radii are independently adjustable in the `:root` CSS block:

```css
--equation-stage-radius: 12px;
--target-indicator-radius: 12px;
```

## Scope

The sandbox is intended for first-order equations. It supports common arithmetic, grouping with parentheses, slash fractions, and basic LaTeX `\frac{numerator}{denominator}` input. Its equivalence check is numerical, so it is designed for interactive practice rather than formal proof or arbitrary symbolic algebra.

## Project

Created by Milad Wassouf. For project updates, see [github.com/Mil-Was/EQLudus](https://github.com/Mil-Was/EQLudus).
