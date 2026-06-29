## Inserting Bolts. 

Every bolt has a `LCS_bolt` It is attached to the lower surface of the head and its x direction points in axial direction towards the thread.

<img width="544" height="363" alt="grafik" src="https://github.com/user-attachments/assets/e6c849b4-c9f6-4142-b826-9949e8373e73" />

The part origin is at the tip of the thread. 

<img width="324" height="414" alt="grafik" src="https://github.com/user-attachments/assets/eab4b09b-346d-4c5a-87cd-05fff121ae10" />

So, the length of the bolt can be determined from the position of the LCS in the part coordinate system.

Inserting a bolt means to establish a fixed joint with reference 1 being a circular arc (perimeter of the hole) and reference 2 being the attachment edge of the LCS in the bolt. The angular offset is modified in order to have random orientations of the bolt heads.

<img width="614" height="292" alt="grafik" src="https://github.com/user-attachments/assets/63ddef7c-b350-4580-9c51-b311eb3312ff" />

The bolt is to be inserted such that the thread points toward the inside of the counterpart. For this we find the attached cylindrical face of the hole and compute its center of gravity. The scalar product between LCS_bolt.x and the vector from the perimeter center to the cog tells whether the joint should be flipped or not.

## Inserting Nuts

Nuts require two selections. 

1. A circular edge or a circular face identifying the end of the part onto that the nut is to be placed.
2. A planar face to define the final placement of the nut. 

The nut is placed at the intersection between the axis of the threaded part and the attachment surface.







