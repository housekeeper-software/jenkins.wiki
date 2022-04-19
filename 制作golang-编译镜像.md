# 制作镜像
~~~
FROM golang:latest as builder

ENV GO111MODULE "on"
ENV GOPROXY "https://goproxy.cn,direct"
ENV CGO_ENABLED 1
~~~

# 编译
~~~
docker run --rm  -v /go/src:/src -w /src/jingxi.cn/advertserver -e GOOS=linux -e GOARCH=amd64 --name go_builder golang_cn:latest go build
~~~