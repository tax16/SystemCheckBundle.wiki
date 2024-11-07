## Docker compose file example## 
create file docker-compose.yml inside your project:

```yaml
services:
    nginx-proxy:
        image: jwilder/nginx-proxy
        container_name: nginx-proxy
        ports:
            - '80:80'
        volumes:
            - '.docker/nginx/conf/conf.d/client_max_body_size.conf:/etc/nginx/conf.d/client_max_body_size.conf:ro'
            - '/var/run/docker.sock:/tmp/docker.sock:ro'
        networks:
            - shared-network

    nginx:
        build: .docker/nginx
        container_name: nginx
        environment:
            VIRTUAL_HOST: mon-site.localhost
        volumes:
            - '.docker/nginx/conf/conf.d:/etc/nginx/conf.d:ro'
            - './:/var/www/'
            - '/home/trakotonirina/dev-env/tahiana/bundle/SystemCheckBundle:/var/www/bundles/SystemCheckBundle'
        links:
            - php-fpm:php
        networks:
            - shared-network

    php-fpm:
        build: .docker/php-fpm
        container_name: php-fpm
        volumes:
            - './:/var/www/'
            - '/home/trakotonirina/dev-env/tahiana/bundle/SystemCheckBundle:/var/www/bundles/SystemCheckBundle'
        dns:
            - 8.8.8.8
            - 8.8.4.4
        networks:
            - shared-network

    db:
        platform: linux/x86_64
        image: mysql:5.7
        volumes:
            - db_data:/var/lib/mysql
        restart: always
        ports:
            - "3306:3306"
        environment:
            MYSQL_ROOT_PASSWORD: password
            MYSQL_DATABASE: yourdb
            MYSQL_PASSWORD: password
        networks:
            - shared-network
        
        # phpmyadmin
    phpmyadmin:
        depends_on:
            - db
        image: phpmyadmin
        restart: always
        ports:
            - "8090:80"
        environment:
            PMA_HOST: db
            MYSQL_ROOT_PASSWORD: password
        networks:
            - shared-network


    redis:
        image: redis:alpine
        container_name: redis
        ports:
            - "6379:6379"
        networks:
            - shared-network

    elasticsearch:
        image: elasticsearch:8.8.0
        container_name: elasticsearch
        environment:
            - discovery.type=single-node
            - ES_JAVA_OPTS=-Xms512m -Xmx512m
            - xpack.security.enabled=false
        ports:
            - "9200:9200"
        networks:
            - shared-network

    postgres-server:
        image: postgres:14
        container_name: postgres-server
        environment:
            POSTGRES_USER: 'user'              # Default PostgreSQL user
            POSTGRES_PASSWORD: 'password'       # Password for the default user
            POSTGRES_DB: 'mydatabase'           # Default database to be created
        ports:
            - "5432:5432" # Expose PostgreSQL port
        volumes:
            - postgres-data:/var/lib/postgresql/data  # Persist data
        networks:
            - shared-network

    rabbitmq:
        image: rabbitmq:management
        container_name: rabbitmq
        environment:
            - RABBITMQ_DEFAULT_USER=user
            - RABBITMQ_DEFAULT_PASS=password
        ports:
            - "15672:15672"  # RabbitMQ management interface (optional)
            - "5672:5672"    # RabbitMQ messaging port
        networks:
            - shared-network

volumes:
    db_data:
    postgres-data:
networks:
    shared-network:
```