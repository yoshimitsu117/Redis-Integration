# Redis-Integration
This repo basically provides detailed guideline on how to integrate redis prominent features with java stack for projects

Setup Redis#
There are essentially two ways you can use Redis:

•
Cloud Redis: A hosted and serverless Redis database-as-a-service (DBaaS). The fastest way to deploy Redis Cloud via Amazon AWS, Google Cloud Platform, or Microsoft Azure.
•
Getting Started
•
Videos
•
Free Sign-up
•
On-prem/local Redis: Self-managed Redis using your own server and any operating system (Mac OS, Windows, or Linux).
If you choose to use local Redis we strongly recommend using Docker. If you choose not to use Docker, use the following instructions based on your OS:

The docker run command below exposes redis-server on port 6379 and RedisInsight on port 8001. You can use RedisInsight by pointing your browser to http://localhost:8001.

# install
$ docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest

You can use redis-cli to connect to the server at localhost:6379. If you don’t have redis-cli installed locally, you can run it from the Docker container like below:

# connect
$ docker exec -it redis-stack redis-cli
