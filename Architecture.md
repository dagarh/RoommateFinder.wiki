# Overview
# Technology Stack
## Languages
- React.js​
- CSS​
- TypeScript​
- MySql​
- Spring Boot​
- Spring Data JPA​
- Hibernate​
## Tools
- Firebase​
- Expo​
- Swagger​
- API Gateway​
- Spring REST​

## Infrastructure
# Solution Design
## High-level Context view
Here is a sample view:

![high level diagram](https://github.com/dagarh/RoommateFinder/assets/55580232/4c7135b1-0160-406d-97f1-2904ddc9924c)


# Container view

![container update-new1](https://github.com/dagarh/RoommateFinder/assets/55580232/235b655a-ddb4-4c07-b457-090fbac13b41)



# System Context diagram

![WhatsApp Image 2024-02-06 at 20 11 23_b3467491](https://github.com/dagarh/RoommateFinder/assets/55580232/1dd58bf3-e787-47d0-90b9-93849751ab22)


# Non-functional requirements
- Accessibility: Our solution will follow Web Content Accessibility Guidelines (WCAG) to ensure it's usable by as many people as possible

- Capacity & Scalability: We will designed to handle growth in users and data, utilising firebase that scales resources according to demand.

- Availability: High availability can be achieved by deploying the application on cloud services. This will be after we achieve all the functionalities in the roommate finder application.

- Performance: Optimisation for speed and responsiveness, with a focus on minimising load times and ensuring smooth interactions.​

- Quality & Testability: commitment to high-quality code with comprehensive unit, integration and user acceptance testing.​

- Usability: The use of a mobile frontend with React JS suggests a focus on a responsive and user-friendly interface. Usability can be further improved through user testing to ensure the app is usable by as many people as possible.

- Testability: Architecture designed for easy testing, with automated tests. The layered architecture with separate concerns allows for better testability.
# Assumptions

- Cloud Services: The diagram assumes the use of cloud-based services for storage (Firebase Blob Store) suggesting an assumption that cloud providers can ensure data durability and high availability.

- Separation of Concerns: The architecture implies a micro-services approach with a clear separation of concerns, such as having distinct services for registration/authentication and general app functionality.

- Security and Authentication: The presence of a Register/Auth service and the mention of access token verification suggest an assumption that security measures are in place for user authentication and authorisation.

- Stateless Services: Given the API Gateway's role in routing requests, there is an assumption that the backend service like RoommateFinder are stateless and do not maintain user session information, which is typically handled by auth service by saving the tokens.

- Data Consistency: The use of SQL databases implies an assumption that the application requires strong consistency for transactions, which is typical for user data and authentication information.

- Layered Architecture: Each service is assumed to follow a layered architecture model, which is aimed at organising code for separation of concerns, reusability, and maintainability.