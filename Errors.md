An error occurred trying to connect: Post https://192.168.xx.xxx:2376/v1.19/containers/create: x509: certificate is valid for 127.0.0.1, 10.0.2.15, not 192.168.xx.xxx

boot2docker delete
boot2docker init
boot2docker start
$(boot2docker shellinit)
docker run hello-world