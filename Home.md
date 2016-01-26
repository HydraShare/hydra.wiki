#HydraShare
Hydra is a web platform that allows users to share example files from Grasshopper (Dynamo coming soon).  Efficiently export your scripts to the Hydra repository using the Grasshopper and Dynamo components so you can share with the community!

If you would like a video that walks you through the installation, click [here](https://www.youtube.com/watch?v=bt34UvzLwgY)

## Getting Started
### Step 1 – Create an Account
* Visit https://github.com/join
* Fill out the require information to setup a personal account
* Choose your plan (free)

### Step 2 – Download Desktop Client
GitHub Desktop provides a fast, easy way to contribute to projects from OS X and Windows
* Visit https://desktop.github.com/
* After installing, go ahead and launch the client
* You will prompted to designate a repository location
(by default this points to C:\Users\user\Documents\GitHub)

### Step 3 – Fork!
A fork is a copy of a repository and can be accomplish in two simple steps
* Navigate to the repo at https://github.com/HydraShare/hydra
* In the top-right corner of the page, click Fork
(Make sure to select @yourusername)

### Step 4 – Grab Components
* [Download the Grasshopper Component](https://github.com/HydraShare/hydra-grasshopper/raw/master/userobject/Hydra_ExportFile.ghuser)
* Launch Grasshopper and navigate to File->Special Folders->User Object Folder
* Move the downloaded component to this location
* Right click the component, navigate to properties, and select unblock
* Reload Grasshopper by typing "GrasshopperUnloadPlugin" followed by "Grasshopper" in the Rhino command prompt
* The Hydra Tab should now appear in the Grasshopper menu under the "Extra" tab
### Step 5 - Upload
* Supply the required inputs
![Hydra Component Image](https://raw.githubusercontent.com/HydraShare/hydra-grasshopper/master/resources/Grasshopper_component.JPG)
* Return to the GitHub application and press sync located in the upper right corner
* [View the results!](http://hydrashare.github.io/hydra/)

(Note that if a target folder is not specified the default location is the default GitHub location mentioned above)

### Notes for Use:
If you rename a Hydra, you'll create a new entry. If you want to cull out the older versions (under the earlier names) navigate to your local Hydra folder in the default GitHub location or otherwise), delete the older files there, and then commit and push your changes.