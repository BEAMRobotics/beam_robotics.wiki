# WIP

This code is written to provide a semi-automated tool that can:
- Sort bridge images into categories of interest to inspectors
- Label bridge images on a pixel wise basis for structural defects

This semi-automated tool makes use of traditional pixel-wise segmentation techniques in addition to manual adjustments for easy labelling.

This code organizes images in a certain file structure for easy integration with the Keras ImageDataGenerator. The images are organized based on the following category tree (bold indicates a final save directory):
- Visible
   - Material
      - Damage
      - No Damage
   - Object
      - Damage
      - No Damage
   - Structure
- Infrared
   - Material
      - Damage
      - No Damage
   - Object
      - Damage
      - No Damage
   - Structure

If the image receives a label of Damage or No Damage, this code will enable pixel-wise labeling for:

- Visual Images with at least one of:
   - No damage (0)
   - Cracking (1)
   - Spalling (2)
o	Corrosion Staining (3)
•	Infrared images with at least one of:
o	No damage (0)
o	Delamination (1)

*Note that if the image is labeled as No Damage, the code will automatically label all pixels as No Damage.

If the image is labeled as Damage, the user will follow the following process of pixel-wise labeling for each damage type present in the image:
