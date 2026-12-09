# GAME_PROGRAM-EX--1

### Name: Ashqar Ahamed S T
### Reg No.: 212224240018

# Aim:
To implement and demonstrate various material effects in Unreal Engine, including emissive, roughness, and metallic properties, using the Material Editor.


# Procedure:
1.Create a New Material: Open Unreal Engine. In the Content Browser, right-click and select Material. Name it M_EffectsDemo.

2.Apply Base Color: Open the material. Add a Vector Parameter or Constant3Vector node and connect it to the Base Color input. Add Emissive Effect:

3.Add a Multiply node. Connect a Constant3Vector (for emissive color) and a Scalar Parameter (for intensity). Connect the result to the Emissive Color input.

4.Control Roughness: Add a Scalar Parameter node and connect it to the Roughness input. Lower values = shinier surface, higher values = rougher surface.

5.Control Metallic Property: Add a Scalar Parameter node and connect it to the Metallic input. 0 = non-metal, 1 = fully metallic.

6.Save and Apply Material: Save the material. Apply it to any mesh in the scene (like a sphere or cube) to preview the results.

# Output:

## Emission:

<img width="1010" height="697" alt="Emission" src="https://github.com/user-attachments/assets/b55b7c9e-9ec6-4f39-857d-dd3d383280e9" />

## Roughness and Metallic:

<img width="913" height="693" alt="rough_metalic" src="https://github.com/user-attachments/assets/e892a4d5-5e49-4ad5-8c8c-bd4b24ae79d4" />

## Mesh:

<img width="1387" height="931" alt="Mesh" src="https://github.com/user-attachments/assets/7847bf87-0efd-4edf-a4e4-283e0912e810" />

# Result:
Thus, Emissive, Roughness and Metallic properties were successfully created implemented to a mesh in Unreal Engine.
