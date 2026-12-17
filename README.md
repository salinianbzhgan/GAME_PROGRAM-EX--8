# GAME_PROGRAM-EX--8

# Experiment: Creating a Landscape, Adding Foliage, and Applying Landscape Material in Unreal Engine

## AIM

To create a landscape in Unreal Engine, apply a suitable landscape material, and populate the terrain with foliage such as trees and plants using the Foliage Tool to create a natural environment.

## ALGORITHM

1. Launch Unreal Engine and open the project.
2. Create a new landscape using the Landscape Mode.
3. Configure the landscape dimensions, section size, and resolution.
4. Generate the landscape terrain and adjust its shape using sculpting tools.
5. Create or import a suitable landscape material.
6. Apply the material to the landscape surface.
7. Import foliage assets such as trees, bushes, and grass.
8. Open the Foliage Tool and add the required foliage meshes.
9. Configure foliage density, scale, and placement settings.
10. Paint foliage across the selected landscape region.
11. Adjust the distribution and spacing of foliage objects.
12. Preview the environment and save the completed level.

## PROCEDURE

### Step 1: Creating a Landscape
- Open Unreal Engine and launch the project.
- Navigate to the Modes panel and select **Landscape Mode**.
- Select the Manage tab.
- Choose the Create option.
- Configure the landscape dimensions, section size, and number of components.
- Click Create to generate the landscape.
- A large terrain surface will appear in the viewport.

### Step 2: Sculpting the Landscape
- Open the Sculpt tab in Landscape Mode.
- Select the Sculpt tool.
- Adjust the brush size and strength.
- Click and drag over the landscape to create elevations and depressions.
- Use Smooth and Flatten tools to refine the terrain.
- Create a suitable terrain shape for foliage placement.

### Step 3: Creating and Applying Landscape Material
- Navigate to the Content Browser.
- Right-click and select Material.
- Name the material `M_Landscape`.
- Open the Material Editor.
- Add suitable texture samples for the landscape surface.
- Connect the texture outputs to the Base Color and other required material inputs.
- Compile and save the material.
- Select the landscape actor in the viewport.
- Locate the Landscape Material property in the Details panel.
- Assign `M_Landscape` to the landscape.
- Verify that the material is correctly displayed on the terrain.

### Step 4: Importing Foliage Assets
- Import foliage assets such as trees, bushes, and grass into the Content Browser.
- Ensure that the imported assets are suitable for landscape placement.
- Organize the foliage meshes into appropriate folders.
- Verify that the meshes are visible and properly configured.

### Step 5: Adding Foliage Using the Foliage Tool
- Open the Modes panel and select **Foliage Mode**.
- Drag the required static mesh assets into the Foliage panel.
- Select the foliage meshes that need to be placed.
- Configure the foliage settings, including:
  - Density
  - Scale
  - Random Rotation
  - Placement Radius
  - Ground Slope Angle
- Adjust the settings according to the desired foliage distribution.

### Step 6: Painting Foliage on the Landscape
- Select the required foliage meshes in the Foliage panel.
- Choose the Paint tool.
- Adjust the brush size and density.
- Click and drag over the landscape to distribute trees and plants.
- Use different foliage meshes to create a natural environment.
- Adjust the spacing and distribution to avoid excessive overlapping.

### Step 7: Reviewing and Saving the Environment
- Inspect the landscape from different viewport angles.
- Verify that the landscape material is applied correctly.
- Check the distribution and density of the foliage.
- Make necessary adjustments to the terrain and foliage placement.
- Save the level and project.

## OUTPUT

<img width="1531" height="975" alt="image" src="https://github.com/user-attachments/assets/2c02a804-1e72-4be3-afbc-753c1a3de320" />


## RESULT

Thus, a landscape was successfully created in Unreal Engine, a suitable material was applied to its surface, and foliage assets such as trees and plants were distributed using the Foliage Tool. The terrain was transformed into a natural environment with appropriate foliage placement.
