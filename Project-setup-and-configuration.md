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


* **Dockerize Application**
The steps for containerizing the application is contained in the **Dockerfile**. Each line is accompanied with comments to provide further clarity on each step. <br />
**Note:** A nodejs image was used so as to enable **pm2 integration** in order to start, restart and monitor the application.


* **Docker Workflow**
This workflow builds the 




