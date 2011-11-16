# Import IFC models

There is currently two methods for loading IFC models into BIMsurfer, both using the opensource BIMserver project.

## Running BIMsurfer locally on your computer

Modern web browsers have security measures built in to prevent applications from accessing your computer. 
For this reason, if you wish to run BIMsurfer locally on your computer you should follow these instructions: 
https://github.com/bimserver/BIMsurfer/wiki/How-to-run-BIMsurfer-on-your-local-computer

## Connecting directly to a BIMserver

1. First, you must have an instance of a BIMserver running somewhere.
   Let's say that you have BIMserver running at `http://localhost:8080`.
2. Open BIMsurfer in your web browser
3. Open the **File** menu in the top left-hand corner and select **BIMserver Project**
<center><img src="http://bimsurfer.org/files/2011/11/wiki-menu-file.png" alt="The file menu"></center>
4. In the dialog that comes up:
<center><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-bimserver-connect.png" alt="Connect to the BIMserver instance"></center>
  * Enter the BIMserver url (e.g. `http://localhost:8080`)
  * Enter your username (e.g. `admin@bimserver.org`)
  * Enter your password (e.g. `admin`)
  * Click on **Login**
5. If you've been succesfully authenticated, a list of available projects will be shown:
<center><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-bimserver-choose.png" alt="Choose the BIMserver project"></center>
  * Select the project you want to view (e.g. `Vogel-Gesamt`)
  * Click on **Open**

## Exporting and loading a SceneJS file

1. First, you must have an instance of a BIMserver running somewhere.
   Let's say that you have BIMserver running at `http://localhost:8080`;
2. Point your web browser to the BIMserver application (e.g. `http://localhost:8080`)
3. Login to the BIMserver
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-login.png"></center>
4. Create a new project (E.g. `Vogel-Gesamt`)
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-screen-main.png" alt="The main BIMserver screen"></center>
  * Click on **Add Project**
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-add-project.png" alt="Add a new project"></center>
  * Click on **Save** to see your new project
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-new-project.png"></center>
5. Upload an IFC file to the project (E.g. `Vogel_Gesamt.ifc`)
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-upload-ifc.png" alt="Upload an IFC file"></center>
6. Once the IFC file is completely uploaded, *Refresh the page*...
7. To download the model to your computer:
  * Select **SceneJS** from the dropdown box
  * Click on **Download**
  * Once the raw file is displayed in your web browser, right click and select **Save As...** (or the equivalent command in your web browser)
  * Select a location on your computer to place the file, and give it a name ending in the `.json` extension.
<center><img src="http://bimsurfer.org/files/2011/11/wiki-bimserver-save-json.png" alt="Save the SceneJS JSON file"></center>

Now the file is saved to your computer. To open the file in BIMsurfer, follow these steps:


    SIDE NOTE: If you're running chrome or chromium you need to explicitly allow the browser to open local 
               files on your machine...
    
    To do this for chrome, please run chrome with these flags:
    
    > google-chrome --enable-webgl --allow-file-access-from-files
    
    or for chromium:
    
    > chromium-browser --enable-webgl --allow-file-access-from-files
    
    (You could also create shortcuts similar to these on Ubuntu)
    /opt/google/chrome/google-chrome %U --enable-webgl --allow-file-access-from-files
    or
    /usr/bin/chromium-browser %U --enable-webgl --allow-file-access-from-files

1. Open BIMsurfer in your web browser
2. Open the **File** menu in the top left-hand corner and select **SceneJS File**
<center><img src="http://bimsurfer.org/files/2011/11/wiki-menu-file.png" alt="The file menu"></center>
3. In the dialog that comes up:
<center><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-import-file.png" alt="Import File dialog"></center>
  * Click on **Choose File**
  * Select the file you exported previously from BIMserver (e.g. `Vogel-Gesamt.json`)
  <center><img src="http://bimsurfer.org/files/2011/11/wiki-dialog-import-file-choose.png" alt="Choose the file"></center>
  * Click on **Open**