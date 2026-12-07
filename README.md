# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 06.12.2026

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
### Procedure – Gear Mechanism Design (18 Steps)

1. Create a New Sketch and change Document Settings from Part Design to Hybrid Design.

2. Select the Top Plane and create a vertical midpoint line of 22 mm from the origin, followed by an inclined line of 20 mm.

3. Create a horizontal line of 30.30 mm, followed by an inclined line of 18.85 mm.

4. Create a vertical line of 15.98 mm, an inclined line of 18.85 mm, a horizontal line of 30.39 mm and an inclined line of 20 mm.

5. Use Sketch Dimensions to set the origin-to-inclined-point distance to 17.60 mm and the distance between the 30.39 mm and 15.98 mm lines to 14.10 mm.

6. Complete the sketch and create two circles at the top, each with a diameter of 3 mm.

7. Use Sketch Dimensions to position the two circles by maintaining distances of 4 mm and 2.75 mm from the respective lines.

8. Create two more circles of 3 mm diameter at the middle of the sketch and maintain a distance of 10.30 mm between them.

9. Create two circles of 3 mm diameter at the end of the sketch and maintain distances of 5 mm and 4 mm from the line.

10. Create a circle of 17 mm diameter and set its distance from the line to 13 mm using Sketch Dimensions.

11. Extrude the sketch by 3 mm, select New Component and save it as Base Plate.

12. Create a new component on the Top Plane. Open Utilities → Add-ins → Scripts and Add-ins and select Spur Gear.

13. Set the Spur Gear parameters: Module – 1.125 mm, Gear Thickness – 3 mm, Root Fillet Radius – 0.1 mm and Hole Diameter – 3 mm.

14. Create a centre slot of 31 mm length and 8 mm height in the gear. Add an inner circle of 3 mm diameter.

15. Extrude the gear by 3 mm as a New Component and save it as Gear Module.

16. Create another component on the Top Plane. Draw two circles of 7 mm and 3 mm diameters at the origin and repeat them at a distance of 31 mm. Join the outer circles using lines, mirror the lines and maintain a 1.5 mm distance from the centre line. Trim unwanted portions. Extrude by 3 mm as a New Component and save it as Connection Rod.

17. Create another component on the Top Plane. Draw a centre-point slot of 22 mm length and 10 mm height. Add two inner circles of 3 mm diameter. Create a perpendicular line from the inner slot point and extend it. Use Sketch Dimensions to set the distance to 34.39 mm and the angle to 157.67°. Extrude by 3 mm as a New Component.

18. Copy and paste the Gear Module, Connection Rod and sharper teeth component. Assemble all components onto the Base Plate using Assemble → Joint. Connect the Gear Module to the Base Plate, the Connection Rod to the Gear Module, and the sharper teeth component to the Base Plate and Connection Rod. Change the joints from Rigid to Revolute to enable motion. Finally, create a drawing and display it in Shaded View.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1665" height="782" alt="Screenshot 2026-12-07 133549" src="https://github.com/user-attachments/assets/4037f23d-459f-488d-99cb-6a347d274343" />
<img width="1917" height="832" alt="Screenshot 2026-12-06 213518" src="https://github.com/user-attachments/assets/dffa63e4-1a70-42de-af3e-814b494a89e4" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
