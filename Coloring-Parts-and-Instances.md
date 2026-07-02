There is a macro `paint.py` which assigns standard colors to parts. For background and implementation see [Claude skill](https://github.com/mkraska/FreeCAD_for_Eitech/blob/main/Skills/Eitech%20FreeCAD%20workbench.md), in German.

- If the color is assigned to a body in a library file (PartDesign parts), then this sets the standard color for this parts and any instances in assemblies initially have this color.
- If the color is assigned to a link (part instance) in an assembly, the default color is overridden.

This avoids the need to provide separate library parts for color variants. Each part has a default color, that you can change in the assembly.

As of FreeCAD 1.1.1 this override is stored in the file but not respected upon re-opening of the file. This is fixed in 26.3.0dev. For the time being, the macro `refresh_colors.py` re-activates the override after loading the file.

<img width="983" height="711" alt="grafik" src="https://github.com/user-attachments/assets/5a4c15cc-b9a1-4f4d-993e-5b4a77535753" />

The macro provides a dialog with the following colors:

#### Row 1 – Rubber/Plastic (Shininess 0.05–1.0)
| Name        | Diffuse (R,G,B)       | Hint                                                                 |
|-------------|------------------------|-----------------------------------------------------------------------|
| Black       | (0.228, 0.228, 0.228) | Lightened for better edge visibility                                  |
| Red         | (0.792, 0.148, 0.148) |                                                                         |
| Orange      | (1.000, 0.506, 0.008) | Shininess=1.0, warm-orange specular – prevents a yellowish tint       |
| Yellow      | (0.784, 0.659, 0.000) |                                                                         |
| Beige (C13) | (0.992, 0.729, 0.004) | From HTML `#fdba01`; only occurs in box C13; treated like Yellow (matte, Shininess 0.05), values derived analogously to Yellow |
| Blue        | (0.004, 0.329, 0.635) |                                                                         |
| Grey        | (0.678, 0.710, 0.741) | Plastic grey                                                           |
| White       | (1.000, 0.984, 0.941) | Slightly off-white                                                     |

#### Row 2 – Metal + Standard Reset (Shininess 0.90)
Based on the FreeCAD default material: Diffuse (173,181,189), Ambient (85,85,85),
Specular (136,136,136), Shininess=90 (GUI) = 0.90 (internal).
The bluish tint is kept, only the brightness is scaled.

| Name          | Diffuse scale | Diffuse (R,G,B)       |
|---------------|----------------|------------------------|
| Metal light   | ×1.30          | (0.882, 0.923, 0.964) |
| Metal medium  | ×1.00          | (0.678, 0.710, 0.741) |
| Metal dark    | ×0.65          | (0.441, 0.461, 0.482) |
| Standard      | ×1.00          | same as Metal medium – reset |