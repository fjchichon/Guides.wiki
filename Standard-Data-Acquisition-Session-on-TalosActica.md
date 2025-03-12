# 1.  Waiting for the Cassette with you grids

The facility staff will insert the cassette with your samples in the microscope. The User Interface will show this

<img src="https://github.com/user-attachments/assets/5bdd8e41-29d4-46a2-89f8-976f4b402a6f" width="40%">

> [!Caution]
> Temperatures must reach normal levels. Just Wait

> [!Tip]
> You can use this waiting time to write the grid labels and register the session on EMHUB system

# 2.  Inventory
To use the grids on the cassette, the system must check the cassette position by position. It takes 10 minutes. 
Once the Docker temperature reaches -170 ºC. Click on ´Inventory´

<img src="https://github.com/user-attachments/assets/8d8e8373-9f1e-4886-bb47-b7d34e569e25" width="40%">

> [!NOTE]
> You can stop the procedure if all your grids have been checked.

![image](https://github.com/user-attachments/assets/4748f974-b131-4b91-a41a-08c11e3877cc)


# 3. Create the Session
Select the ATLAS Tab in EPU Software 
The window should be open on the right screen

![image](https://github.com/user-attachments/assets/642bc932-155f-4d26-bea2-bf93ab965b73)

## 3.1. Open Atlas Tab in EPU and open the Session Setup Menu
<img src="https://github.com/user-attachments/assets/ec686a4f-1b6b-4881-919d-ddf38a1e8586" width="40%">

## 3.2. Click on the `New Session` 
![image](https://github.com/user-attachments/assets/bfa47370-405d-42a3-a363-958234a01215)

## 3.3. Click on YES on the popup menu
![image](https://github.com/user-attachments/assets/2f85f411-88f0-4161-abb1-9b0ab159db16)

## 3.4. Select the Sesion NAME. 

> [!Important]
> IT IS CRUCIAL TO THE SYSTEM TO FOLLOW THE RULES. Follow this format only
> If the folder doesn't match those rules, it will be deleted in 5 days.

### _DATE_: 2025_02_11
### _USER-NAME_: User-Surname (Normal -)
### _SESSION_ID_: 00000
### ATLAS
### link them with "_"
## 2025_02_11_User-Surname_00000_ATLAS

> [!Tip]
> Copy the last project and modify the Date, USER, and ID. Be careful. 

![image](https://github.com/user-attachments/assets/16f9f38b-5c4d-4e44-a1b8-ee867ca12e5f)

Click on Apply. It will create the folder for you

# 4. Screening.
Several samples could be selected from this menu to acquire ATLAS. 

![image](https://github.com/user-attachments/assets/0491afb7-7d45-4bd8-a004-11aa1a39bb0b) 
> * Green dot = grid is on the column
> * tic = grid is selected for ATLAS Acquisition.

Click on START in the upper Part.

![image](https://github.com/user-attachments/assets/a8ec7c6c-e647-4586-9ab8-9165626aacab)

> [!Note]
> The software will insert the sample for you if it is not in the column.

At the end of the procedure acquisition, colours will appear on the ATLAS. 

<img src="https://github.com/user-attachments/assets/f2ca055e-f4a2-494c-9dff-0390ad1c7803" width="40%">

> [!Note]
> Colors are not always reproducible; they are randomly selected for each acquisition based on grey levels. Nevertheless, Cyan tends to be the thinner squares

# 5. Start Acquisition Session.
## 5.1.- Go to EPU TAB and click on New Session

![image](https://github.com/user-attachments/assets/75be449f-51dc-4e58-8e45-a30cc92ce46b)

A PopUp menu will appear

![image](https://github.com/user-attachments/assets/4e8e8e20-039b-42a7-bb3c-af12140dd9d3)

> [!WARNING]
> STOP AND THINK. Otherwise, you will run into big trouble.

Unless you are sure about it, it is better to click NO and set up everything from the beginning

## 5.2.- Name the session and select grid-type

### Select the Sesion NAME. 
> [!Important]
> IT IS CRUCIAL TO THE SYSTEM TO FOLLOW THE RULES. Follow this format only
> If the folder doesn't match those rules, it will be deleted in 5 days, or it will not be associated with ATLAS on folder in the Backup
### DATE: 2025_02_11
### USER-NAME: User-Surname (Normal -)
### SESSION_ID: 00000
### DATA
### GRID#
### link them with "_"
## 2025_02_11_User-Surname_00000_DATA_#

> [!Tip]
> Copy the name of the ATLAS Folder and change ATLAS to DATA. Be careful. 

![image](https://github.com/user-attachments/assets/c51c4e65-f2a7-4351-a9ea-1bd6166be824)

### Select grid Type and Geometry 
![image](https://github.com/user-attachments/assets/7f167519-2ffd-4d9d-8f15-a44afa593249)

> [!NOTE]
> Geometry will appear if you select Holey Gold if they are Hexaufoil grids

### Select Session type. 
* Automated: As in Multigrid. You will not be able to add and erase holes. It will follow only Ice Filters
* Manual: Normal behavior with the Prepare all Squares Button

### Select Acquisition Mode. 
* Accurated: Classical. IS will not be used. It will center all holes
* Faster: AFIS (Image Shift movement). It is set up to 8 microns. To modify change txt file in EPU Setup

### Select Tilted Acquisition and Phase Plate if required.
![image](https://github.com/user-attachments/assets/f6feb737-a3f5-464d-bbe3-fe22174ffadf)


# 6.- Name CryoFlow Folder 

> [!NOTE]
> Check if CryoFlow is selected (Down right icon corner)
![image](https://github.com/user-attachments/assets/ef74e26a-7ed6-44bd-8672-7779e0252dcf)

### Click on Select
![image](https://github.com/user-attachments/assets/5c941f11-8b52-4a5c-b653-3e134cc488cc)
> [!NOTE]
> Another window (CryoFlow webpage) will appear

> [!important]
> Follow the rules. Otherwise, everything will be cumbersome. 
## 6.1.- FOLDER: Every user or project could have their own. Also, 
DATA_USER_ID could be used. Just erase _DATA_#

![image](https://github.com/user-attachments/assets/5b45fccd-9df8-4720-a9be-d22416cd9f6f)

Click `OK`

## 6.2.- WORKFLOW
Click on Single Particle with Processing

![image](https://github.com/user-attachments/assets/036b82b1-dcc9-4004-94ef-5873fec9e684)

Just erase _DATA_# in the Name menu, so leave DATA_USER_ID 


![image](https://github.com/user-attachments/assets/b2ba5dc2-1180-4f71-a594-15a26b31817f)

Click OK

![image](https://github.com/user-attachments/assets/967b3109-f8b9-44c3-9aad-243f7a20fc2e)

## 6.3.- IMAGING
Click on Imaging

![image](https://github.com/user-attachments/assets/dafcec26-f8d1-4b78-b2a3-7c2a83c0b90e)

Leave all and click OK

## 6.4.- Check everything and click Apply

![image](https://github.com/user-attachments/assets/25a80888-dd5f-4683-8674-f6343942a745)


NEW menus will appear

![image](https://github.com/user-attachments/assets/5c6c6789-1bc5-4162-b09d-3258d5ad796c)

# 7. Square Selection
There are several filters to be used.

![image](https://github.com/user-attachments/assets/62a1da9c-ece7-4317-95ff-602dc2408f6d)

> [!TIP]
> Select the first two distinct squares to set up the ice filter. then the rest.
![image](https://github.com/user-attachments/assets/c8a4ad53-0425-4852-a833-887aa9ad1881)

Click right and click on `select´ to add square to the list

> [!TIP]
> click and Show and Change to modify the order and minimize stage movement

![image](https://github.com/user-attachments/assets/5276d05f-53a6-40e7-9b45-d182d2770ed3)

> [!TIP]
> In change, click left one by one in your desired order.

# 8. Hole Selection
Toolbar

![image](https://github.com/user-attachments/assets/8cc39356-fe63-4611-ace0-d25ba2126219)


Eucentrycity must be done. 

> [!TIP]
> Go to Stage in UI menu and move 10000 minus 
![image](https://github.com/user-attachments/assets/6437764a-4107-4d97-a338-71742ee14007)

## 8.1.- Move to the first square with Previous and Next square icons. Visualize this on the down left part of the screen
![image](https://github.com/user-attachments/assets/b86461c5-556a-4a3d-9a88-8a549a5690a3)

## 8.2.- Click on Eucentricity.
If everything works ok, the image of the square will appear, and the Z must be in green and around -100 +- 50

## 8.3.- Mark and select holes
Click on `Measure and Hole Size` button. Zoom to the two rings 

![image](https://github.com/user-attachments/assets/a2bd39ac-e804-4e43-bb50-938c8a482a11)![image](https://github.com/user-attachments/assets/837c2af9-6ea7-4975-b63e-25b06b0b7efd)

> [!Caution]
> Fit to the holes in orthogonal, not diagonal.

> * Click on the `loupe` to find holes
> * Click on `Remove hole close to gridBar`
> * Click on `Next square` `Eucentricity`
> * Click on  `Eucentricity`

## 8.4.- Set up filters and run all
> * Click on the `loupe` to find holes
> * move red lines to fit the grey level of your desire

![image](https://github.com/user-attachments/assets/db25a337-b312-4ce3-a5e1-b9b8b4fb71ea)

 
![image](https://github.com/user-attachments/assets/7959686f-c328-4942-a798-73de3316ec0c)

> [!TIP]
> white area shows the grey level of the hole where the cursor is placed. Use it as a guide. 

## 8.5.- Once Happy, click on `Prepare all Squares`
It will take a while. After all was done, everything could be reviewed.
> * Click on the `brush` to delete holes if needed.

> [!TIP]
> Ctrl, Shift and mouse will should allow you to use the brush in a faster way. Make it bigger and also invert the selection to add holes faster.


# 9.- Template Definition
## 9.1.- Go to a hole you can distinguish, click right and `go to here` or `go to location` if is selected. This is crucial to detect if Image Shifts must be corrected. 
![image](https://github.com/user-attachments/assets/a731c770-751b-4cd7-af07-dd6b417836ab)


## 9.2.- Select `Template Definition` in the menu panel.

![image](https://github.com/user-attachments/assets/2124adc9-abce-4635-80e2-3f3616c2ccfe)

## 9.3.- Click on `Acquire`
## 9.4.- Click `Detect and center hole`

![image](https://github.com/user-attachments/assets/d0c1521e-564f-4916-b30f-acc893bc8cf9)

> [!Warning]
> If the hole is not the one you choose. Then, Image Shift must be calibrated. 

> * Click on `acquisition Area` to select areas. Those green areas can be moved to fit the hole. Square mark the FOV.
> * Select, in the upper menu, the right focus dispersion to your sample and click on the two square to copy to all the areas.
![image](https://github.com/user-attachments/assets/3f8d0f9f-91f2-434b-b105-7ef760b4445c)


## 9.5.- Click on the blue area (FOCUS) to select focus potions. Normally `After centering` and `Objective lenses`. Automatic positioning tents to work
## 9.6.- Select the Pink icon for `Drift Measurement Area`and let it fit the FOCUS AREA. Then select Every GridSauere and a threshold from 0.16 to 0.12

![image](https://github.com/user-attachments/assets/7e488785-1586-44ed-935e-d4ef8361c300)

You can always test shots on the `Template Execution` pannel menu 

# 10.- Refine the Beam

