TASK 1
First we created the directory myapp/ with the required files.
<img width="792" height="535" alt="image" src="https://github.com/user-attachments/assets/118a67ce-2eb7-4f71-8611-f396869bd43d" />
After building and running here is the outcome:
<img width="1919" height="651" alt="Capture d'écran 2025-10-17 112936" src="https://github.com/user-attachments/assets/76f94b67-554d-43a5-a1b3-3bce943a5c1d" />
TASK 2: Volumes
First we created a new volume and we run it 
docker volume create mysql_data
after that we stop and remove the container and we recreate it attaching the same volume so no data is lost.
Here is the proof of persistance with the a test database
<img width="1919" height="913" alt="Capture d'écran 2025-10-17 114101" src="https://github.com/user-attachments/assets/e9b654c1-d42c-489f-9e9a-72670b30b103" />


