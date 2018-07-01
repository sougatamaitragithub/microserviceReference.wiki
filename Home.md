Welcome to the microservice Reference implementation wikki.

The goal of Current Project is to define a reference implementation of Microservice Architecture using Spring Cloud Netflix Component.

In order to develop a full MSA implementation, the current project uses Spring Netflix 1.x versions. In the initial commit version, you will only find a vanilla / basic implementation including Eureka Service discover, Zuul proxy, Ribbon, Feign components only. But in order to protect all the concerns of MSA much more components are needed apart from the said components. So, with the time progresses I will slowly include the components which will help us to define a complete MSA reference architecture.

To know more detail about MSA architecture, its concerns and patterns, you can follow my blog [MSA](http://sougata-maitra.over-blog.com). 
 
I would like to list down the concers that I am trying to address in my Reference Architecture Implementation - 
1. Discovery Server
2. API Gateway
3. Service Load Balancing
4. Service Resilience
5. Security  - Mostly oauth.
6. Containerization and deployment.
7. Logging and Exception traces.
8. Microservice Documentation.
9. Microservice Monitoring.
10. Service Tracing. 