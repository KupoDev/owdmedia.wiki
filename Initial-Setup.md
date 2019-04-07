# Prerequisites 

**Install git on development machine**  
https://git-scm.com/download/win  

**Install Nodejs on development machine**  
https://nodejs.org/en/download  
Verify installation by running on windows CMD or powershell `node -v` 10.15.X should display otherwise verify Nodejs installation 

**Install Anguliar-CLI**  
On windows CMD or powershell run the following line:  
`npm install -g @angular/cli`  
Verify installation by running on windows CMD or powershell `ng version` Angular CLI version should display alongside its dependencies  

**Clone repository in to local development machine**  
On windows CMD or powershell on a familiar directory run  
`git clone https://github.com/KupoDev/owdmedia.git` this in turn will prompt to type in github username and password  

**Install project dependencies**  
On windows CMD or powershell `cd owdmedia` this shall move to the root of the project  
To install project dependencies run `npm install`

## Add Carousel images
Due to Git-hub limitations this must be done manually.  
Once the project is cloned go to src/assets/ and create a folder named `carrousel` and dump all images that require to be displayed when loading a carousel 