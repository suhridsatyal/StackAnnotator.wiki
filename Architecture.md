## Overview
Our project is comprised of two independent applications, the **[Web UI or frontend](https://github.com/suhridsatyal/StackAnnotator/wiki/Architecture#web-ui-application)** and **[backend](https://github.com/suhridsatyal/StackAnnotator/wiki/Architecture#backend-application)** that communicate with each other. They can even be deployed on different servers. The **Web UI** application communicates to the **backend** through a RESTful **[API](https://github.com/suhridsatyal/StackAnnotator/wiki/API-Documentation)**.

![Architectural Diagram](https://s14.postimg.org/tax5lpsa9/Phase2_Structure_Diagram2.png)


The application is served through Nginx and uWSGI. Nginx acts as a http server and reverse proxy. It serves the frontend as static files, and serves backend by forwarding the request to uWSGI. uWSGI executes the Django backend.

This application is packaged in a docker container. The container holds the whole application: frontend, backend, and the database. For details about container setup, configuration, and deployment scripts, see code in [`devops`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/devops) folder.

## Architecture and Directory Guide
The entire project is located inside the [`stack_annotator`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator) folder. 
It is broken into two components; the **Web UI or frontend** and **backend**: 


### Web UI Application
**_Directory_**

The Web UI application is located entirely inside the [`assets`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets) folder, where you will find at the root directory tool configurations (for grunt, bower etc), that will compile the code located in [`assets/app`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app), and output to the folder `dist` (note: this folder is created at compile time).

Inside [`assets/app`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app) you will find three folders; [`images`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/images) [`styles`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/styles) and [`scripts`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/scripts) for image resources, stylesheets (Sass CSS) and the frontend code respectively. 

**_Architecture_**

The frontend code is written with Backbone.js and RequiresJS for MVC project structuring (Just a note; the code architecture looks very similar to the Django MVC architecture).

At the [`root`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/scripts), we have routes.js which provides url mappings to views located in the [`assets/scripts/views`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/scripts/views) folder. These views, which contain the main logic of the application, will utilise templates located in the [`assets/scripts/templates`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/scripts/templates) folder to generate HTML (using jQuery and Underscore.js), as well as models located in the [`assets/scripts/models`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/assets/app/scripts/models) folder to encapsulate and retrieve resources from remote APIs (in particular, our backend API and the stackexchange API). 

### Backend Application
**_Directory_**

The backend application is located entirely inside the [`annotator`](https://github.com/suhridsatyal/StackAnnotator/tree/develop/stack_annotator/annotator) folder, where you will find a typical Django project code framework (files such as `views.py`, `models.py`, `urls.py` etc).

**_Architecture_**

If you are not familiar with Django MVC framework, [`urls.py`](https://github.com/suhridsatyal/StackAnnotator/blob/develop/stack_annotator/annotator/urls.py) describes the endpoint (url) mappings, directing resource requests to handlers (called 'Views') in [`views.py`](https://github.com/suhridsatyal/StackAnnotator/blob/develop/stack_annotator/annotator/views.py). [`models.py`](https://github.com/suhridsatyal/StackAnnotator/blob/develop/stack_annotator/annotator/models.py) describes the Django Models that correspond to relations in the Postgres database (provided by the Django ORM). We use the "Django REST framework" libraries to implement the request handlers, which also provides a web interface for each endpoint.

Tests are provided in [`tests.py`](https://github.com/suhridsatyal/StackAnnotator/blob/develop/stack_annotator/annotator/tests.py) to illustrate API behavior as well as perform sanity checks. 
