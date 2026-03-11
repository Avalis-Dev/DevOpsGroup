For this assignment I used resources like https://www.geeksforgeeks.org/devops/dockerize-your-flask-app/ and Gemini (for explaining and learning), so I would understand what am I doing and why am I doing it.

1. Application Setup

First of all I set up "app.py" and "requirements.txt" which Docker uses to run the app. In the "requirements.txt" I used only Flask==3.0.2 (version), so the app won't install all of libraries using "pip freeze > requirements.txt" which was inside of the GFG article. The Flask==3.0.2 version is lightweight, good for this technical work and won't break this if a new version of Flask comes out.

2. Dockerfile Optimization

Moving onto the Dockerfile I made these structural changes:

The GFG article copies everything into WORKDIR at once and then runs pip install. Instead I first copy ONLY the "requirements.txt" and run the installation. Only AFTER that, it copies the rest of the app code using "COPY . .". Thanks to this, if the app code changes but dependecies don't, Docker remembers to step 3, and skips the installation and builds the image significantly faster. In a real-world scenario with 50+ large libraries it saves firm a lot of CI/CD waiting time.

I added the "--no-cache-dir" flag to the pip install command. This ensures Python doesn't save the installation files cache files. Since a Docker container is essentially a one-time "box", caching these installation files is unnecessary and only bloats the image by megabytes. This makes the container smaller and faster to load.

3. Running the Application

To run this application I created a "docker-compose.yml" file. I just needed to navigate to this folder in my terminal and run the following command:
docker-compose up --build
The app will then be accessible in a browser at http://localhost:5000.
