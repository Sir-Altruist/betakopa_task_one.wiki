### Deploying Python Flask App with Docker, GitHub Actions, and AWS EC2 using GitHub Runner and PM2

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
This workflow builds the docker image and then pushes it to docker repository e.g dockerhub. It triggers upon **pushing** to the **main** branch or on **pull request** to the **main** branch. <br />
The steps are as follows:
1. Checkout to the repository
2. Login to docker repository passing in the account **username** and **password**
3. Build the docker image passing in the pm2 secret key, public key and machine name
4. Push the image to docker


* **Deployment Workflow** <br />
This workflow pulls and run the docker image in our EC2 Instance. It triggers upon successful completion of the **Docker Workflow**  <br />
The steps are as follows:
1. Checkout to the repository
2. Save EC2 Instance **ssh key** into a directory and set the appropriate permission for the directory
3. Install docker
4. SSH into the EC2 Instance, pull and run the docker image passing the pm2 credentials. This sets the connection between the running container and pm2


* **Spin up an EC2 Instance** <br />
For this scenario, we used Amazon Linux AMI with the default configurations. Docker was installed by passing in the user data upon launching the instance. In addition to **ssh connection**, we also allow **http** and **https**. We also expose port 5000 (Custom TCP) to allow connections from anywhere in the security group. This allows us to access our container port.


* **Accessing the application** <br />
You can access the application through the following routes: <br />
1. **Base route:** <br />
http://54.162.234.240. This returns **"Hello, world"**
2. **Custom route:** <br />
http://54.162.234.240/custom. This returns **"Hello, custom"** <br />

**Note:** Due to the running cost of AWS EC2 Instance, the instance is currently in a **"stopped"** state to prevent incurring cost. Hence, the endpoints are inaccessible at the moment. However, we can put it up again for quick testing.




