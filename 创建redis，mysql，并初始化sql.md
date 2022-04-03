# 安装docker，docker-compose
~~~
apt -y update && apt install -y curl sudo

curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun

systemctl enable docker

systemctl start docker

wget https://github.com/docker/compose/releases/download/v2.4.0/docker-compose-linux-x86_64

cp docker-compose-linux-x86_64 /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose

ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose

docker-compose --version
~~~
# 编写docker-compose.yml
~~~
version: '3.8'
services:
        redis:
                image: redis:alpine
                container_name: "redis"
                volumes:
                        - /data/redis/conf:/usr/local/etc/redis/:ro
                        - /data/redis/data:/data:rw

                command: /bin/sh -c "redis-server /usr/local/etc/redis/redis.conf"
                restart: always
                environment:
                        - TZ=Asia/Shanghai
                network_mode: host
                logging:
                        driver: "json-file"
                        options:
                                max-size: "200k"
                                max-file: "1"
        mysql:
                image: mysql:5.7
                container_name: "mysql"
                restart: always
                environment: 
                        - TZ=Asia/Shanghai
                        - MYSQL_ROOT_PASSWORD=82893388
                        - MYSQL_DATABASE=ccenter5
                logging:
                        driver: "json-file"
                        options:
                                max-size: "200k"
                                max-file: "1"
                network_mode: host
                volumes:
                        - /data/mysql/data:/var/lib/mysql
                        - /data/mysql/init:/docker-entrypoint-initdb.d/
                command:
                        --character-set-server=utf8mb4
                        --collation-server=utf8mb4_general_ci
                        --explicit_defaults_for_timestamp=true
                        --lower_case_table_names=1
                        --max_allowed_packet=128M
                        --sql-mode="STRICT_TRANS_TABLES,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION,NO_ZERO_DATE,NO_ZERO_IN_DATE,ERROR_FOR_DIVISION_BY_ZERO"
networks:
        coocare:
                driver: bridge

~~~
~~~
- /data/mysql/init:/docker-entrypoint-initdb.d/: sql文件放在 /data/mysql/init目录下
这里需要注意，必须指定 - MYSQL_DATABASE=xxx，否则sql不会执行
~~~