## Creating Docker Images

**Step 1:** Create an dockerfile(name) file in the same folder as hello-world.py
![image](https://github.com/user-attachments/assets/af7d12d2-092a-4769-8f12-20c8b4440df1)

**Step 2:** Install docker extensions in vs code
![image](https://github.com/user-attachments/assets/fe4e946b-d01e-44a6-a482-82adfeae9912)

**Step 3:** Enter the code in Dockerfile
![image](https://github.com/user-attachments/assets/6a965fc7-c587-44c3-93d4-db579346b100)

**Step 4:** Open command prompt in that folder
Run `docker build -t varunapriyas/22it052-docker .`
![image](https://github.com/user-attachments/assets/6c98fb4f-2610-4df4-a263-a0fa3a3a6967)

**Step 5:** Image is created so 
Run `docker images`
![image](https://github.com/user-attachments/assets/7da26fb1-a4b7-48f0-8a54-d2743133e612)

**Step 6:** Then Run `docker login`
![image](https://github.com/user-attachments/assets/48fd3611-c205-412e-aa7d-487752c598a6)

**Step 7:** Run `docker push varunapriyas/22it052-docker`
![image](https://github.com/user-attachments/assets/1f16efb7-85e0-43fc-9396-a8e61b840245)

**Step 8:** Create an file named as compose.yml in the same folder

**Step 9:** Code in compose.yml file
![image](https://github.com/user-attachments/assets/d9030e8e-ecda-42a7-9541-9a2730b70b2b)

**Step 10:** Run `docker compose up`
![image](https://github.com/user-attachments/assets/f25b8872-b83b-43f5-ba07-c50553332640)

**Step 11:** Run `docker compose up -d`
![image](https://github.com/user-attachments/assets/ce18d43c-80a5-4c2a-99d9-f96ab1542852)

**Step 12:** Check the localhost:5001 and localhost:5005
![image](https://github.com/user-attachments/assets/355f7590-dc54-4cd8-85c3-66b0064dcc18)
![image](https://github.com/user-attachments/assets/6891567c-1f64-4a4b-a416-5a3e334483f7)












