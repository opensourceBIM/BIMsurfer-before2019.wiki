# Import IFC models

There is currently two methods for loading IFC models into BIMsurfer, both using the opensource BIMserver project.

## Connecting directly to a BIMserver

1. First, you must have an instance of a BIMserver running somewhere.
   Let's say that you have BIMserver running at `http://localhost:8080`.
2. Open BIMsurfer in your web browser
3. Open the **File** menu in the top left-hand corner and select **BIMserver Project**
<br><img src="http://bimsurfer.org/files/2011/11/wiki-menu-file.png" alt="The file menu">
4. In the dialog that comes up:
<br><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-bimserver-connect.png" alt="Connect to the BIMserver instance">
  * Enter the BIMserver url (e.g. `http://localhost:8080`)
  * Enter your username (e.g. `admin@bimserver.org`)
  * Enter your password (e.g. `admin`)
  * Click on **Login**
5. If you've been succesfully authenticated, a list of available projects will be shown:
<br><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-bimserver-choose.png" alt="Choose the BIMserver project">
  * Select the project you want to view (e.g. `Vogel-Gesamt`)
  * Click on **Open**

## Exporting and loading a SceneJS file

1. First, you must have an instance of a BIMserver running somewhere.
   Let's say that you have BIMserver running at `http://localhost:8080`;
2. Point your web browser to the BIMserver application (e.g. `http://localhost:8080`)
3. Login to the BIMserver
4. Create a new project (E.g. `Vogel-Gesamt`)
5. Upload an IFC file to the project (E.g. `Vogel_Gesamt.ifc`)
6. Once the IFC file is completely uploaded, *Refresh the page*...
7. To download the model to your computer:
  * Select **SceneJS** from the dropdown box
  * Click on **Download**
  * Once the raw file is displayed in your web browser, right click and select **Save As...** (or the equivalent command in your web browser)
  * Select a location on your computer to place the file, and give it a name ending in the `.json` extension.

Now the file is saved to your computer. To open the file in BIMsurfer, follow these steps:

1. Open BIMsurfer in your web browser
2. Open the **File** menu in the top left-hand corner and select **SceneJS File**
<br><img src="http://bimsurfer.org/files/2011/11/wiki-menu-file.png" alt="The file menu">
3. In the dialog that comes up:
  <br><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-import-file.png" alt="Import File dialog">
  * Click on **Choose File**
  * Select the file you exported previously from BIMserver (e.g. `Vogel-Gesamt.json`)
  <br><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-import-file-choose.png" alt="Choose the file">
  * Click on **Open**


## TODO...

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-upload-ifc.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-screen-main.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-save-json.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-new-project.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-add-project.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-screen-main.png">

<img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-login.png">