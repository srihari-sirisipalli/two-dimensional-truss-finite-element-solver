# Two-Dimensional Truss Finite Element Solver

A MATLAB script that analyses plane pin-jointed trusses with the direct stiffness method. It reads node and element data from an Excel workbook, assembles the global stiffness matrix, solves for the free degrees of freedom, and reports nodal displacements, nodal forces (including support reactions), member forces and member stresses. It can also plot the truss before and after deformation.

## Files

| File | Purpose |
|------|---------|
| `twodtruss.m` | The solver script with a text menu. |
| `trussdata.xlsx` | Example input: a six-node, seven-member truss loaded at its free end. |

## Input workbook format

The input is an `.xlsx` workbook with two sheets. The first row of each sheet is a header row and is ignored. Use one consistent set of units throughout (for example N, mm and N/mm²).

### Sheet 1: nodes

One row per node, seven columns:

| Column | Meaning |
|--------|---------|
| Node number | Integer node ID. |
| X | X coordinate of the node. |
| Y | Y coordinate of the node. |
| Fx | Applied force on the node in the X direction. |
| Fy | Applied force on the node in the Y direction. |
| Mx | 1 if the node is free to move in X, 0 if it is restrained in X. |
| My | 1 if the node is free to move in Y, 0 if it is restrained in Y. |

### Sheet 2: elements

One row per member, four columns:

| Column | Meaning |
|--------|---------|
| Node i | Node number at the first end of the member. |
| Node j | Node number at the second end of the member. |
| E | Young's modulus of the member. |
| A | Cross-sectional area of the member. |

### Input rules

- Number the nodes 1, 2, 3, ... N with no gaps. The script uses the node number directly to locate degrees of freedom.
- No two nodes may share a node number or the same coordinates.
- No two members may connect the same pair of nodes.
- The structure must be restrained against rigid-body motion, or the stiffness matrix is singular.

The script checks the first three rules and stops with a message if one is broken.

## How to run

1. Copy the input workbook into the MATLAB current folder. The script opens the workbook by file name, so it must be in the current folder or on the MATLAB path.
2. Run the script from the MATLAB Command Window:

   ```matlab
   twodtruss
   ```

3. At the first menu, enter `1` to print the input format or `2` to choose the workbook in a file dialog.
4. After the solve, choose an output from the results menu:

| Key | Output |
|-----|--------|
| 1 | Plot of the truss before (blue) and after (red) deformation. Line width scales with member area. |
| 2 | Displacement of each node: node number, Ux, Uy. |
| 3 | Force on each node in X and Y, including support reactions. |
| 4 | Force in each member: node i, node j, force. |
| 5 | Stress in each member (force divided by area). |

Any other key leaves the results menu. You can then return to the first menu to analyse another workbook.

## Limitations

- Member forces and stresses are reported as magnitudes. The output does not state whether a member is in tension or compression.
- The deformation plot uses true displacements with no scale factor, so small displacements may not be visible.
- Only nodal point loads are supported. Member self-weight, thermal loads and support settlements are not modelled.
