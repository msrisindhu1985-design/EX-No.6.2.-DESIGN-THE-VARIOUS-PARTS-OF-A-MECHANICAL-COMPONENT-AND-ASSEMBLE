# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:29/11/2026
### NAME : DHARSHINI S.S
### REF NO: 26019502

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

### STEP 1: Model the Side Profile (Legs, Seat & Backrest Posts)
  1.Open Fusion and click Create Sketch on the Right (YZ) plane.
  2.Press L (Line) and draw the side profile of the chair using these dimensions: • Front Leg: Height = 46 (adjusting 43 to 46 keeps the total height at 102), Width = 4 • Seat Depth: Overall front-to-back = 40, Seat Thickness = 6 (top of seat sits at 46 from the origin) • Rear Leg / Backrest Post: Total Height = 102, Width = 4
  3.Click Finish Sketch.
 4.Press E (Extrude), select the entire side profile, and extrude it by 4 (Operation: New Body). This creates the right side frame of the chair.

### STEP 2: Mirror to Create the Left Side Frame
 1.Go to Construct > Midplane (or Offset Plane) to create a symmetry plane in the center of the chair: • Select the outer face of the frame you just extruded and offset it inward by -17.5 (half of the 35 overall width).
 2.Go to Create > Mirror: • Object Type: Bodies • Objects: Select the chair frame body • Mirror Plane: Select the 17.5 offset plane • Click OK. The outer width between the two frames is now 35.

### STEP 3: Add the Seat and Backrest Slats
 1.Click Create Sketch and select the inner vertical face of the right rear backrest post.
 2.Press R (Rectangle) to draw the two backrest slats between the front and back edges of the post (4 wide): • Upper Slat: Place the top edge 4 below the top of the post (102), and set its height to 12. • Lower Slat: Place its top edge 4 below the bottom of the upper slat (since 16 - 12 = 4), and set its height to 12 (giving a 20 gap above the seat).
 3.Click Finish Sketch, press E (Extrude), select both slat rectangles, set Extent Type to To Object, and click the inner face of the opposite post (Operation: Join).
4.To fill in the seat, create a sketch on the inner face of the seat rail (32 long between the 4-thick front and rear legs, 6 thick), and Extrude > To Object across to the opposite side rail (Operation: Join).

### STEP 4: Create the 2D Engineering Drawing
Once the 3D chair is complete, generate the exact 2D sheet shown in your photo:

 1.Save your file (Ctrl + S / Cmd + S).
 2.In the top-left workspace switcher, change Design to Drawing > From Design.
 3.Choose your sheet size (e.g., A3 or A4, ISO standard) and click OK.
 4.Place Base View (Front View): Click on the left side of the sheet to place the Front View. Set Style to Visible Edges and click OK.
 5.Project Views: Click Projected View on the toolbar, click your Front View, and drag to the right to drop the Side View, then drag diagonally to drop the Isometric View. Press Enter.
 6.Show Hidden Lines on Isometric View: Double-click the Isometric View and change its Style to Visible and Hidden Edges.
 7.Add Dimensions: Press D (Dimension) and click edges or points on the Front and Side views to place all your measurements (102, 35, 40, 56, 20, 16, 12, 4, 6).

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
<img width="601" height="580" alt="6 2" src="https://github.com/user-attachments/assets/d2e00099-9956-4e62-80d3-c5d394eb042e" />

## OUTPUT:
<img width="980" height="685" alt="Screenshot 2026-12-07 111152" src="https://github.com/user-attachments/assets/77a7683b-9161-4cd9-acf6-4527406624e4" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
