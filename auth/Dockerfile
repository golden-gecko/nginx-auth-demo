FROM python:3.14-alpine

WORKDIR /opt

COPY requirements.txt .

RUN pip3 install -r requirements.txt

COPY src .
