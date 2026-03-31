i create some apis for getting the details.
this is the ER diagram 
backend-assessment/
│
├── docker-compose.yml   👈 (CREATE HERE)
│
├── flask_service/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│   └── customers.json
│
├── fastapi_service/
│   ├── main.py
│   ├── Dockerfile
│   └── requirements.txt


To run and getting the details information:

docker-compose down
docker system prune -a
docker-compose build --no-cache
docker-compose up

> it will take some 2 to 3 minutes
> After that you will get some option choose "v" you will redirect to docker desktop.
> And after that once you start the assesment by clicking the assesment in docker desktop you will get one link click that link.
> you will get the all details which was stored in DB 
> it will be showing you as JSON value type .











