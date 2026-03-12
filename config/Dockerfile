# docker run --name egov-config -d -p 8888:8888 -e profile=prod -e ENCRYPT_KEY=??? egovframework/egov-config
# base image -
FROM gradle:7.4.0-jdk AS builder
WORKDIR /workspace
COPY gradle gradle
COPY gradlew gradlew
COPY build.gradle setting.gradle ./
COPY src src
RUN chmod +x gradlew && ./gradlew bootJar --no-daemon

FROM eclipse-temurin:8-gre
RUN mkdir -p/usr/app/msa-attach-volume/messages
WORKDIR /usr/app
COPY --from=builder /workspace/build/libs/*.jar app.jar
EXPOSE 8000
ENTRYPOINT ["java","-jar","/usr/app/app.jar"]


#FROM eclipse-temurin:17-jdk-alpine
## curl(healthcheck)
## 수정 후 (apk 사용 버전)
#RUN apk update \
#    && apk add --no-cache curl \
#
## directory 생성
#RUN mkdir -p /usr/app/config
## jar 파일이 복사되는 위치
#ENV APP_HOME=/usr/app/
## 작업 시작 위치
#WORKDIR $APP_HOME
## jar 파일 복사
#COPY build/libs/*.jar config.jar
## application port
#EXPOSE 8888
## 실행
#CMD ["java", "-Dsearch.location=/usr/app/config", "-jar", "config.jar"]
