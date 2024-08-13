Welcome to the 7376221CS314-22AM0XG wiki!

# Pulling a Docker image and creating a container 
### * Tried basic cmds on that image

     -> docker pull nginx
     -> docker images
     -> docker ps
     -> docker run -itd nginx
     -> docker stop img_id

![image](https://github.com/user-attachments/assets/20f7bf6f-8eb7-4115-bc0f-795de7df3ec6)
 
     -> docker restart img_id
     -> docker logs img_id

![image](https://github.com/user-attachments/assets/babcbaba-31e9-45ae-9ae9-c2558a2e1bb1)
![image](https://github.com/user-attachments/assets/5965c5f3-c4e2-405d-a6a5-bfad357ed6f3)

# Port Mapping 

     -> docker run -itd -p 7777:80 nginx

![image](https://github.com/user-attachments/assets/98f5c32a-a785-419f-9392-c293bced9c83)
![Screenshot (10)](https://github.com/user-attachments/assets/70e0588b-fa71-4830-93a2-6f54007370d2)

# Created a simple python app

![Screenshot 2024-08-13 105055](https://github.com/user-attachments/assets/b9787ea2-2183-473e-9c1f-02854773906a)

     -> python app.py

![Screenshot 2024-08-12 153916](https://github.com/user-attachments/assets/86cc190d-8b7b-427c-ae7d-cc48262b5a7a)

### "/" and "/get_details"

![Screenshot 2024-08-12 163834](https://github.com/user-attachments/assets/ae02dc04-104d-4896-9847-f460413f6472)

# Containerize the python app

### Create a Dockerfile

![image](https://github.com/user-attachments/assets/04ae8b64-48d9-4e24-9457-3080861893f3)

### Created docker image of the app

     -> docker build -t srisivaram/flask-hello-world .
     -> docker run -itd -p 8877:5000 srisivaram/flask-hello-world
     -> docker start img_id

![image](https://github.com/user-attachments/assets/6b3c6255-6de2-47ce-b1b0-b59921298f77)

![Screenshot 2024-08-12 163834](https://github.com/user-attachments/assets/5babc653-2f55-42cf-86cd-3b892bad4e85)

### Push the image to the docker hub

     -> docker login
     -> docker push srisivaram/flask-hello-world

![image](https://github.com/user-attachments/assets/54e0165b-a403-43c1-8c3a-3f3cde478d19)

# Pulled a friend's docker image

     -> docker pull ritthyk/flask-app
     -> docker run -itd -p 8887:5000 ritthyk/flask-app

![Screenshot 2024-08-13 090506](https://github.com/user-attachments/assets/1319ccdd-fe5a-48ee-b623-2f85b0f972bf)

![Screenshot 2024-08-13 090732](https://github.com/user-attachments/assets/81815d96-9456-4394-a0fe-99e2b072e71b)

     -> docker inspect ritthyk/flask-app

![Screenshot 2024-08-13 093325](https://github.com/user-attachments/assets/3b9f71c3-39b5-475a-bef5-de6deb331c8b)

# Created .tar of a docker image

     -> docker save -o nginx.tar nginx 
     -> docker load -i nginx.tar

![Screenshot 2024-08-13 230657](https://github.com/user-attachments/assets/caf78955-1c8d-4a48-b7a6-82f273a56311)

### moving into root directory of a container 

     -> docker exec -it img_id /bin/bash
     -> exit (to come out of it)

![image](https://github.com/user-attachments/assets/7323dffe-23cf-4354-adb6-332b9d12bf71)

      -> docker history nginx 

![Screenshot 2024-08-13 095218](https://github.com/user-attachments/assets/da7b959c-a3c0-439e-a8a7-13982ae9f405)


# Renamed a container and removed unused images

     -> docker rename nginx ssr
     -> docker system prune

![image](https://github.com/user-attachments/assets/4303462b-29b7-4c91-a999-742437405aef)
![image](https://github.com/user-attachments/assets/14ed7df0-40cf-4929-a942-03a43206f5be)

# Kill a docker

     -> docker kill img_id

![image](https://github.com/user-attachments/assets/d03e7e49-c5a9-4269-85b5-78e275115335)

# Docker Compose 
### Create a Docker compose file

![image](https://github.com/user-attachments/assets/e455bd18-6948-4272-8e90-4c1fcfc16917)

     -> docker compose up

![image](https://github.com/user-attachments/assets/ab32cdcc-b1f6-4dff-89a0-ed35080d8b0d)

     -> docker compose version 
     -> docker compose ps
     -> docker compose down

![Screenshot 2024-08-13 144044](https://github.com/user-attachments/assets/f3cfb33a-a67f-4fdf-8b69-de37c9e08798)

# Created a simple Machine Learning app

![image](https://github.com/user-attachments/assets/3a2c90b0-da84-41c2-b189-9573849283e3)

     -> python app.py

![Screenshot 2024-08-13 160244](https://github.com/user-attachments/assets/6fe0477e-60ba-413a-b7a5-c7efe684e2b4)

# Dockerized the ml app

### Dockerfile for that ml app

![image](https://github.com/user-attachments/assets/ed679c78-428e-476c-802a-7fe4ab151c3f)

     -> docker build -t srisivaram/ml .
     -> docker run -it srisivaram/ml

![image](https://github.com/user-attachments/assets/dc2b5205-69c0-4de9-ad1c-5ba1c87f71ab)

### Push the model to the docker hub
    
    -> docker login
    -> docker push srisivaram/ml

![image](https://github.com/user-attachments/assets/97f95c2e-e078-4b10-add6-20f034960e6e)

