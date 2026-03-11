# 1. Using an official lightweight Python image around 100MB instead of full 1GB+
FROM python:3.9-slim  

# 2. Here we are creating a container called app where the files will go and Docker will work in
WORKDIR /app  

# 3. This will copy the Flask==3.0.2 version from my computer, to the inside of the container
COPY requirements.txt .

# 4. Here it tells Python what dependecoes to Install
RUN pip install --no-cache-dir -r requirements.txt  

# 5. This copies all of other files (app.py) inside container
COPY . .

# 6. Expose port 5000 for Flask 
EXPOSE 5000  

# 7. Command to run the app once the container is on
CMD ["python", "app.py"]

# the . (dot) = current directory