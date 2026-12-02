# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

Step 1: Set Up Workspace & Reference Axes

1. Set units to millimeters (mm) and precision to 0.00. 2. Draw a vertical center line passing through the vertical axis of symmetry. 
3. Establish key horizontal center lines relative to a origin reference (center of the central profile): 
* Top circle center: **65 mm** above the central axis. * Middle lower horizontal reference: **26 mm** below the central axis. 
* Bottom circle center: **24 mm** below the middle horizontal reference (**50 mm** total below central axis). 


Step 2: Draw the Central Profile (Spline / Keyway Design) 

1. Draw the central reference circles from the main origin: * Inner circle: **$\varnothing 40\text{ mm}$** (Radius = 20 mm). * Outer pitch circle: **$\varnothing 66\text{ mm}$** (Radius = 33 mm). 
2. Create the internal circular cutouts: 
* Radius: **��6����**. 
* Position these ��6 semicircular cutouts evenly spaced (Polar Array with 6 items) centered around the central circle profile. 
3. Trim unnecessary arcs to form the continuous internal star/spline shape.


  <img width="672" height="625" alt="Screenshot 2026-12-01 171406" src="https://github.com/user-attachments/assets/23689c26-fc08-4bd7-aa8a-4eea71d1cf6a" />

Step 3: Draw Outer Lugs & Circular Ends 

1. Top Lug: 
* At 65���� above the center, draw an inner hole of **$\varnothing 20\text{ mm}$** (��10����) and an outer boundary circle of **$\varnothing 32\text{ mm}$** (��16����). 
2. Bottom Center Lug: 
* At 50���� below the main center along the vertical center line, draw an inner hole of **$\varnothing 10\text{ mm}$** (��5����) and outer arc of **$\varnothing 20\text{ mm}$** (��10����).
3. Left and Right Lower Lugs: 
* Locate centers at horizontal distance **47����** left and right of vertical center line, and vertical distance **26����** below the main center. 
* Left side: Inner hole radius **��7����**, outer curve radius ** ��10����**. 
* Right side: Outer curve radius **��10����** with symmetric layout. 


Step 4: Draw Connecting Tangent Arcs & Fillets 

1. Upper Outer Curves: 
* Connect top lug outer boundary to central profile using concave arcs of radius **��64����** on both left and right sides (using Tangent-Tangent-Radius / TTR Fillet). 
2. Lower Outer Tangent Arcs: 
* Draw connecting fillets between the central body and side lugs: 
* Left side transition fillet: **��20����**. 
* Right side transition fillet: **��10����**. 
* Draw the bottom arc linking the bottom center lug to side lower lugs with radius **��20����**.

<img width="545" height="600" alt="Screenshot 2026-12-01 171502" src="https://github.com/user-attachments/assets/39e7df6c-e9dd-4a16-a0b3-d8a529db32c0" />

Step 5: Trimming and Dimensioning 

1. Use the **Trim** tool to remove all construction lines, overlapping arcs, and internal geometric entities. 2. Apply centerlines to all circular holes. 
3. Add key dimensions as shown in the diagram ($\varnothing 20$, $\varnothing 32$, $\varnothing 40$, $\varnothing 66$, ��64 , ��20, ��10, ��7, ��6, and linear offsets 65, 26, 24, 47).


## OUTPUT

<img width="662" height="612" alt="image" src="https://github.com/user-attachments/assets/e7443f21-e86d-4c49-ba08-cd6930f4675f" />


<img width="1003" height="707" alt="Screenshot 2026-12-01 172304" src="https://github.com/user-attachments/assets/f727fa2e-328d-46a1-b08c-be277a6dc8ca" />


Result:
       Thus the given sketch is drawn and drafted using fusion 360 tool.

## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
