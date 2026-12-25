FROM node:24-alpine

WORKDIR /opt

RUN npm install -g @angular/cli

COPY package*.json .

RUN npm install

COPY src src
COPY *.json .
