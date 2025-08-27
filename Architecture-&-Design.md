
# Architectural Goals and Constraints 

## Architectural Goals
1. Scalability: The ability of the system to handle growth in workload without performance degradation.
2. Performance: Ensuring that the system responds to and processes information within acceptable time frames.
3. Availability: Creating a system that is consistently operational and accessible to end-users, with minimal downtime.
4. Reliability: Designing the system to function correctly and consistently over time, with the ability to recover from faults.
5. Maintainability: Creating an architecture that allows for easy updates and maintenance without significant downtime or cost.
6. Security: Ensuring that the system is protected against unauthorized access, data breaches, and other security threats.
7. Testability: Designing the system such that it can be easily tested to verify its functionality.
8. Flexibility: The system should be able to adapt to changes without requiring much effort.
9. Usability: Ensuring that the system is user-friendly and intuitive to the target audience, reducing the learning curve.
10. Cost-effectiveness: The architecture should consider overall costs, including development, deployment, and maintenance, without compromising quality.
11. Interoperability: The ability of the system to work with other systems, leveraging APIs or data exchange protocols.
12. Portability: The system should be executable across different environments and platforms with minimal changes.

## Architectural Constraints
1. Technology stack limitations: The chosen technologies (programming languages, frameworks, databases) may impose constraints on what can be achieved or how it can be achieved.
2. Budget: Financial constraints that limit the resources available for implementing and maintaining the system.
3. Timeframe: Projects often have fixed deadlines requiring trade-offs to deliver on time.
4. Operational constraints: Operating systems, hardware specifications, and dependencies on external services.
5. Legacy systems: Existing infrastructure or systems that must be integrated or maintained can limit architectural options.
6. Resource availability: Limitations on human resources (expertise, number of developers) as well as physical resources (servers, data centers).
7. Vendor lock-in risks: Dependence on third-party vendors' platforms and technologies may influence architecture decisions in terms of flexibility and portability.
8. Network Latency: Microservices communicate over the network, which can introduce latency. 
9. Data Consistency: Each microservice is responsible for its own data persistence, leading to challenges in maintaining data consistency across services.
10. Security Concerns: There might be multiple points of potential security vulnerabilities which would require a comprehensive security strategy such as, implementing robust authentication, authorization, and encryption mechanisms.


# System Architecture
This application leverages an API Gateway to route requests to the appropriate downstream service.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/2af8230d-b2df-42db-9315-eb24d9ffb9d7)

Figure 1: The API Gateway in action!

This example application comprises two modules, namely, Product and Customer. There is also a Gateway module which calls the APIs of each of these modules when needed.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/961e5da9-e190-46ee-af90-5bb9624db012)

Figure 2: The Customer Module

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/5db064b5-e01f-487f-9149-606cba46bd78)

Figure 3: The Product Module
