FROM maven AS builder
WORKDIR /opt/server
COPY src /opt/server/src
COPY pom.xml .
RUN mvn clean package

FROM eclipse-temurin 
WORKDIR /opt/server
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
ENV CART_ENDPOINT="cart:8080" \
    DB_HOST="mysql"
COPY --from=builder /opt/server /opt/server
USER roboshop
CMD ["java", "-jar", "shipping.jar"]

