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









