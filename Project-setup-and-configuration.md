### Deploying Python Flask App with Docker, GitHub Actions, and AWS EC2 using GitHub Runner and PM2

* **Introduction** <br />
This documentation provides a step-by-step guide on deploying a Python Flask application with Docker, GitHub Actions, and AWS EC2 using GitHub Runner and PM2. The process involves setting up the Flask application, containerizing it with Docker, creating workflows for continuous integration and deployment, and finally, launching and accessing the application on an AWS EC2 instance.


* **Setup Flask Application**
1. Create virtual environment
```
python -m venv venv
```
2. Activate virtual environment
```
For Windows
venv\Scripts\activate

For Linux
source venv/bin/activate
```
3. Run the flask app
```
flask run or python ./app.py
``` 


* **Dockerize Application** <br />
The steps for containerizing the application is contained in the **Dockerfile**. Each line is accompanied with comments to provide clarity on each step. <br />
**Note:** A nodejs image was used so as to enable **pm2 integration** in order to start, restart and monitor the application.


* **Docker Workflow** <br />
This GitHub Actions workflow builds the Docker image and pushes it to a Docker repository (e.g., DockerHub). It triggers on **pushes** to the **main branch** or **pull requests** to the **main branch**. Steps include: <br /> 
1. Checkout to the repository
2. Login to Docker repository (username and password)
3. Build the Docker image (passing PM2 secret key, public key, and machine name)
4. Push the image to Docker repository


* **Deployment Workflow** <br />
This workflow pulls and run the docker image in our EC2 Instance. It triggers upon successful completion of the **Docker Workflow**  <br />
The steps are as follows:
1. Checkout to the repository
2. Save EC2 Instance **ssh key** into a directory and set the appropriate permission for the directory
3. Install docker
4. SSH into the EC2 Instance, pull and run the docker image passing the pm2 credentials. This sets the connection between the running container and pm2


* **Spin up an EC2 Instance** <br />
For this scenario, an Amazon Linux AMI with default configurations is used. Docker is installed via user data upon instance launch. SSH connection, HTTP, and HTTPS are allowed. Port 5000 (Custom TCP) is exposed to allow connections from anywhere in the security group.


* **Accessing the application** <br />
You can access the application through the following routes: <br />
1. **Base route:** <br />
http://54.162.234.240. This returns **"Hello, world"**
2. **Custom route:** <br />
http://54.162.234.240/custom. This returns **"Hello, custom"** <br />

**Note:** The instance might be in a "stopped" state to prevent costs. Endpoints are inaccessible in this state, but the instance can be started for quick testing.

* **Troubleshooting** <br />
If the application is not accessible, ensure the EC2 instance is running and the Docker container is up.
Check logs for any errors during the Docker build, push, or deployment phases.
Verify the correctness of environment variables and credentials passed during Docker and deployment workflows.




