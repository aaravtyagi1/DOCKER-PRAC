# for runnig this we have to write first make image by doing 
# docker build -t flask-app . 
# the upper command makes the dockerimage now me make the container from this 
# docker run -d -p 80:80 flask-app 
# -d runs this in the background and -p connects the port of host with the port of containers

FROM python:3.7


WORKDIR /app
COPY  . .

RUN pip install -r requirements.txt

ENTRYPOINT ["python", "run.py"]
