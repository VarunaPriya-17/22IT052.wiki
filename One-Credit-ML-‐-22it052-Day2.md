## _Docker Objects:_
DockerFile --> DockerImage --> DockerContainer

## _Docker Analogy_

1. DockerFile
2. Dependencies
3. Building the image
4. Container
5. Docker Hub

**Step 1:** SignIn to docker
![image](https://github.com/user-attachments/assets/e15dea56-ef1e-43f2-a623-6aed37a8d811)

**Step 2:** check docker is running or not
![Screenshot 2025-03-01 102155](https://github.com/user-attachments/assets/5a4f3c1a-ff81-4a4e-825d-2af3fad86a80)

**Step 3:** Run `docker version` in commandPrompt
![image](https://github.com/user-attachments/assets/c3cd69dc-b349-4675-98df-454cb3a965a5)

**Step 4:** Run `docker images`
![image](https://github.com/user-attachments/assets/77d0ec11-dadf-4d89-a476-923549d51291)

**Step 5:** Run `docker pull nginx`
docker image(download)
![image](https://github.com/user-attachments/assets/49d406d7-96a0-46b6-8d67-e79d8c43784c)

**Step 6:** Run `docker images` or `docker image ls`
![image](https://github.com/user-attachments/assets/ac30afdb-2b9f-4d71-b093-08e3f84d0f82)

**Step 7:** Run `docker pull hello-world`
![image](https://github.com/user-attachments/assets/24a11b05-2ff8-4738-bd34-61badba7a016)

**Step 8:** Run `docker images`
![image](https://github.com/user-attachments/assets/dfffecf5-033d-4be1-adc6-fd816e9e4415)

**Step 9:** Run`docker rmi nginx`
To delete and image from the docker
rmi-->remove image
![image](https://github.com/user-attachments/assets/b6e3a802-a9a0-4f7b-a854-437bbd4cc88c)

**Step 10:** Run `docker run hello-world`
This creates the _Container_
![image](https://github.com/user-attachments/assets/ae0c25a1-22d6-465e-825f-1cf447f78824)

**Step 11:** Run `docker ps` or `docker container ls`
![image](https://github.com/user-attachments/assets/647e862d-ad3a-4100-81fc-fcbb356c51e6)

**Step 12:** Run `docker ps -a`
![image](https://github.com/user-attachments/assets/33da3dbf-c59a-4a09-bf7c-914e7609c109)

**step 13:** Run `docker rm 94dee5e0bddf`
container id --> _To Delete container_
![image](https://github.com/user-attachments/assets/94ac92da-c0e8-411a-84d3-5cd1c261d526)

**Step 14:** Run `docker ps -a`
Check wheather the container is avail
![image](https://github.com/user-attachments/assets/94db9063-45d0-405d-a346-6b94eb73d5ae)
After this,
The hello-world image is available in the docker desktop!
(Run -> `docker run hello-world` )
![image](https://github.com/user-attachments/assets/5869a0ed-e503-443d-87e9-36add14e36ec)

**Step 15:** Run `docker pull docker/getting-started`
![image](https://github.com/user-attachments/assets/689f299a-f17d-4941-afa3-277f9c1d78c7)

**Step 16:** Run `docker images` or `docker image ls`
![image](https://github.com/user-attachments/assets/b3bced10-fdda-4b89-82b5-ddf563e3bdf4)

**Step 17:** Run `docker run docker/getting-started`
![image](https://github.com/user-attachments/assets/5d7c9201-8665-4aad-9b93-ef334e76bd92)

**Step 18:** Run `docker run -d docker/getting-started`
![image](https://github.com/user-attachments/assets/0fb03268-5ac9-4224-a9af-bf5ad8e8d1b7)

**Step 19:** Run `docker ps`
![image](https://github.com/user-attachments/assets/2be380ae-1efc-4fa0-bc0e-c03805ce353f)

**Step 20:** Run `docker ps -a`
![image](https://github.com/user-attachments/assets/5c360e24-5c9a-4106-967c-ef6f689c13ab)

**Step 21:** Run `docker container ps`
_To check the port_
![image](https://github.com/user-attachments/assets/b286c085-492f-4c5d-918d-4d33edec74e6)

**Step 22:** Run `docker run -d -p 80:80 docker/getting-started`
when the website is get from another dept
![image](https://github.com/user-attachments/assets/9cdd0206-c0be-4244-819c-36e4613d944f)

**Step 23:** Run `docker run -d -p 52:80 docker/getting-started`
* _To change the port number as our wish_ 
* Change the number --> 
* -p host_port:container-port(-p 52:80)
![image](https://github.com/user-attachments/assets/19ea25ad-8a6a-4c80-b169-c82a7417b5eb)

**Step 24:** Run _localhost:52_ in the browser
![image](https://github.com/user-attachments/assets/9ef24709-9eb0-403d-beeb-14e15809167c)

**Step 25:** Run `docker login`
![image](https://github.com/user-attachments/assets/8bc0c4f0-7d15-49bb-9fd4-9719b7751baf)

**Step 26:** Run `docker logout`
![image](https://github.com/user-attachments/assets/22570291-e848-473d-9c10-95da4389d7a5)

**Step 27:** Create an python file 
![image](https://github.com/user-attachments/assets/f26e89b8-edbe-4a3a-8522-b006cbac72e4)

**Step 28:** Uploaded in the gitHub
![image](https://github.com/user-attachments/assets/bb817c24-d991-4ee4-9811-d6642c725481)

**Step 29:** Run the python file
in vs code-->pip install flask, python hello-world.py
or else
Run in pycharm and enter /getdeatils
![image](https://github.com/user-attachments/assets/1d36572e-82f3-4447-9d3a-c173c84d9692)
![image](https://github.com/user-attachments/assets/414dce9c-8f14-485c-8e4d-56f0d68f4194)

















