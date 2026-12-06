# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:06-12-2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1..Open a part design in Autodesk Fusion. confirm the active unit is set to Millimeter.
<img width="1021" height="608" alt="Screenshot 2026-11-30 185134" src="https://github.com/user-attachments/assets/e4ccfbc7-aec8-4b42-afc9-50180d1c9c40" />


2.Click Create Sketch in the Solid toolbar and select the XZ Plane (Front plane). Select Center Diameter Circle from the Create menu, snap to the origin point, and draw a circle with a diameter of 32 millimeters (matching the 16-millimeter outer radius). 


Select Line from the Create menu, draw two horizontal tangent lines extending 36 millimeters to the right from the top and bottom edges of the circle, and connect their right endpoints with a vertical line.

Click Finish Sketch in the top toolbar.

<img width="457" height="215" alt="Screenshot 2026-11-30 183612" src="https://github.com/user-attachments/assets/f6a53858-5d34-45ec-b7bb-82e7fb667155" />

3.Extrude the main fork block:2 min.Click Extrude in the Create menu on the Solid toolbar. Select the closed side profile, set Direction to Symmetric, set Measurement to Whole Length, and enter a distance of 40 millimeters (11 + 18 + 11 millimeters total width). Click OK to generate the solid base body.

4.Click Create Sketch and select the flat top horizontal face of the solid block. Open the Create and Rectangle menu, choose Center Rectangle or 2-Point Rectangle, and sketch a rectangle starting from the left edge extending 41 millimeters to the right (52 millimeters overall fork length minus the 11-millimeter rear wall thickness) with a width of 18 millimeters centered symmetrically across the middle axis.

Click Finish Sketch, select Extrude from the Create menu, pick the rectangular profile, change Operation to Cut, set Extent Type to All, and click OK.

<img width="512" height="615" alt="Screenshot 2026-12-06 140809" src="https://github.com/user-attachments/assets/74cbf7ad-46c8-42ca-854f-cc21a8840fc6" />


5.Click Create Sketch and select the flat outer vertical face of one of the fork arms. Select Center Diameter Circle from the Create menu, snap to the center point of the 16-millimeter outer arc, and draw a circle with a diameter of 16 millimeters. 

Click Finish Sketch, open Extrude from the Create menu, select the 16-millimeter inner circle, set Operation to Cut, set Extent Type to All, and click OK.

6.Click Create Sketch and select the flat rear vertical face of the fork body. Select Center Diameter Circle from the Create menu, place the center point at the exact midpoint of the rear face (20 millimeters from the side edges and 16 millimeters from the top and bottom edges), and enter a diameter of 18 millimeters.

Click Finish Sketch, click Extrude in the Create menu, select the 18-millimeter circle, set Operation to Join, enter a distance of 32 millimeters, and click OK.

7.The Measure dialog displays a total distance of 84.000 mm.Click from design and mark dimesions.

<img width="358" height="367" alt="Screenshot 2026-11-30 183630" src="https://github.com/user-attachments/assets/80c5160d-8595-422c-bcde-2487215c0b48" />


## INPUT:

<img width="992" height="697" alt="Screenshot 2026-12-06 145501" src="https://github.com/user-attachments/assets/d989ab05-2f1e-4e2f-ba73-76eaa10c381f" />


## OUTPUT:
<img width="833" height="877" alt="Screenshot 2026-12-06 151654" src="https://github.com/user-attachments/assets/caa5788e-2888-4979-b2d0-eabcafca155a" />


## RESULT:
Thus, 3D model is created from orthographic projection.
