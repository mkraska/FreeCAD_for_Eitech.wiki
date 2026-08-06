There is more than one way to do it. One of them is outlined here. Objective is to have a lightweight model still looking realistic when zooming in. It is not meant to actually reflect the standard geometry or being fit for 3D printing.

- Create a cylinder and add a chamfer to the tip

  <img height="100" alt="grafik" src="https://github.com/user-attachments/assets/97ca5d69-260b-4e29-8977-44fb4677698f" />
  <img height="100" alt="grafik" src="https://github.com/user-attachments/assets/e3d2b376-8f53-43a9-9725-2e62d36817c6" />

- Create a cutting tool (sketch) and add a SubtractiveHelix to the part with appropriate settings for pitch and heigth. Make the heigth greater than actually required, then you can make longer bolts by just increase the height of the initial cylinder.

  <img  height="200" alt="grafik" src="https://github.com/user-attachments/assets/0db1418c-a4c3-487e-a7b9-9c345a9bfaf1" />
  <img height="200" alt="grafik" src="https://github.com/user-attachments/assets/b60a17a2-5855-41ab-adb4-51c34e7205ba" />
  <img height="200" alt="grafik" src="https://github.com/user-attachments/assets/76709779-8449-4f75-b676-244b9af166b7" />

- Add a cylinder (head)

  <img height="200" alt="grafik" src="https://github.com/user-attachments/assets/a1cf8b7f-3094-440f-8203-12421433624a" />

- Add the slot. First, a sketch is created on the top of the head, then this sketch is extruded removing material.

  <img height="200" alt="grafik" src="https://github.com/user-attachments/assets/3d8a440a-6ca6-4198-afe0-b9e408dc5ebe" />
  <img height="200" alt="grafik" src="https://github.com/user-attachments/assets/fe434db0-3a7d-4b11-ac21-17a4ca8ddffe" />

- Add a local coordinate system and label it "LCS_bolt". The origin is at centerline at the interface between head and shaft. Z points towards the tip. The  system is used to place the bolt in holes and to determine its length.

  <img  height="200" alt="grafik" src="https://github.com/user-attachments/assets/a50ba73a-50cc-4264-8661-e1d7edd0c320" />

