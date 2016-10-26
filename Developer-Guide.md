Deployment
-------------------------
Execute the following steps:

 - `docker pull ubuntu:16.04`
 - `cd devops; make`
 - `./deploy.sh`

To change settings (e.g. Access Tokens), enter the container's teminal with
following command:

`docker exec -i -t stackannotator /bin/bash`

You can add your keys to `settings.py` and `config.js` inside the container.
After adding the keys, restart nginx and uwsgi:

`service nginx restart && supervisorctl restart uwsgi`

For troubleshooting, check `Dockerfile`


Development Environment
-----------------------

**Pre-requisite**: The host needs to have essential libraries like `git` and `docker`.


**Setup**

 - `docker pull ubuntu:16.04`
 - `cd devops; make`
 - `./run-dev.sh`


**General Information**

 - Git repository on your host is mounted on the container at `/opt/StackAnnotator`.
 - Container exposes port 80 and 9000, these are mapped to host ports
   80 and 9000 respectively


Development Workflow
=====================

- Start the container

- Change code on your host.
  Use your keys to twitter, google, and stackoverflow in django and backbone
  setting files.

- Put the following line in `/etc/hosts`:

  `127.0.1.1	stackannotator.com www.stackannotator.com`

  Then visit `stackannotator.com`.

- If you want to work on the front-end independently, go to
  `stack_annotator/assets` on your host, and execute `grunt serve`.
  If you want to serve frontend from the container, execute 
  `make` in `stack_annotator/assets` inside the container.

- If you want to work on the backend, ensure that your code is covered
  by unit tests. To run unit tests, execute `python manage.py test`.
  When working on backend, you might want to use development server.
  To do so, stop nginx and uwsgi services inside the container. Then execute
  `stack_annotator/run_dev` inside the container. This will serve the backend
  on port `80`. 

Configuration
==============
To use this application, you will need your Twitter, StackOverflow, and Google keys.
Twitter and Google keys should be placed in `settings.py` of the backend.
StackOverflow key should be placed in `config.js` of the frontend.
