FROM node:20.20.2-alpine3.22 AS builder
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install


FROM node:20.20.2-alpine3.22
RUN adduser -S roboshop && addgroup -S roboshop -G roboshop
ENV MONGO=true \
    MONGO_URL= "mongodb://mongodb:27017/users" \
    REDIS_URL="redis://redis:6379"
WORKDIR /opt/server
USER roboshop
COPY --from=builder /opt/server /opt/server
CMD ["node", "server.js"]

