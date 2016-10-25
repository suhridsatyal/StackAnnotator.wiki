## Code Base Description
The entire project is located inside the "stack_annotator" folder. 
It is broken into two components; the **frontend** and **backend**: 

### Frontend Code
The frontend code is located entirely inside the "assets" folder, where you will find at the root directory tool configurations (for grunt, bower etc), that will compile the code located in "assets/app", and output to the folder "static" (note: this folder is created at compile time).

Inside "assets/app" you will find three folders; "images" "styles" and "scripts" for image resources, stylesheets (Sass CSS) and the frontend javascript code respectively. 

The frontend code is written with backbonejs and requiresjs for MVC project structuring (Just a note; the code structure looks very similar to the Django code structure). 
At the root, we have routes.js which provides url mappings to views located in the "assets/scripts/views" folder. These views will utilise templates located in the "assets/scripts/templates" folder to generate HTML (using underscore.js), as well as models located in the "assets/scripts/models" folder to retrieve resources from remote APIs (in particular, our backend API and the stackexchange API). 

### Backend Code
The backend code is located entirely inside the "annotator" folder, where you will find a typical Django project code framework (files such as views.py, models.py, urls.py etc).

Architecture Diagram here

