# docker-compose.yml
~~~
version: '3.1'
services:
        samba:
                container_name: "samba"
                image: "dperson/samba:latest"
                networks: 
                        - samba
                restart: always
                privileged: true
                environment:
                        - "TZ=Asia/Shanghai"
                        - "USER=xxx;xxx"
                        - "NMBD=True"
                        - "RECYCLE=False"
                volumes:
                        - "/var/lib/jenkins/build:/dist"
                ports:
                        - "139:139"
                        - "445:445"
                logging:
                        driver: "json-file"
                        options:
                                max-size: "200k"
                                max-file: "1"
                command:
                        -s "dist;/dist;yes;no;no"
                        -w "WORKGROUP"
                user: root
networks:
        samba:
                driver: bridge

~~~