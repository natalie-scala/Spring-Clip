# Spring-Clip
This block creates a customizable serpent spring clip with toggle and retractable tongue, based on inputs like Bend Radius, Unit Count, Spring Thickness, Spring Width, and Tongue and Toggle dimensions. Initially used to secure the access panel of nTop’s 3D-printed Class 1 UAV (Summer 2026). 

The block produces a single implicit body of the clip. It can be permanently attached to or integrated into a larger Object A (e.g. an access panel) by its frame, while its tongue temporarily snaps into a recess in Object B (e.g. a fuselage) to lock the assembly in place.

# Components:
Spring: the serpentine (zig-zag) portion that compresses for clip actuation

Tongue: the extension at the end of the spring that interfaces with the alignment hole in Object B

Toggle: the protruding tab used to manually compress the spring and retract the tongue

Frame: the outer border that integrates the clip into Object A

# Inputs:
Bend Radius: the radius of the spring arcs – to impact spring length and compressibility

Unit Count: refers to one complete snaking unit of the spring that includes one direction and its return – to impact spring length and compressibility

Spring Thickness: the diameter of the serpentine spring – to impact compressibility

Spring Width: determines the length of the straightaways of the spring – to impact dimensions and compressibility

Tongue Length: total length of the tongue geometry. 
Note: This value is not accurate to how much it actually protrudes from the frame; for more accuracy check the “True Tongue Protrusion” variable at the bottom of the custom block.

Standard Dimension Inputs:

Tongue Width and Thickness: for dimension and strength considerations of latching engagement

Toggle Length, Width, Height: for user ergonomics
