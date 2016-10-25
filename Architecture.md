Architecture Diagram here

The project is located inside the "stack_annotator" folder and is broken into two components; the frontend and backend: 

The frontend code is located entirely inside the "assets" folder, where you will find at the root directory tool configurations (for grunt, bower etc), that will compile the code located in "assets/app", and output to the folder "static" located at the root of the project.
Inside "assets/app" you will find a backbonejs project using requiresjs for project structuring.  

The backend code is located entirely inside the "annotator" folder, where you will find a typical django project code framework (files such as views.py, models.py, urls.py etc).
