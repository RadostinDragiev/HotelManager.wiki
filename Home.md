1. Setup project
    1. Technologies:
        - [x] Java 21
        - [x] Spring Boot
        - [x] Spring Data JPA
        - [ ] Spring Actuator
        - [ ] Spring Security
        - [ ] Spring HATEOAS
        - [ ] Spring DevTools
        - [ ] ModelMapper
        - [x] MariaDB
        - [x] HSQLDB - for tests
        - [x] Lombok
        - [ ] Prometheus
        - [ ] Grafana
    2. Branches
        - Setup branch rules
        - main - stable -> deploy to Render
        - test - once a week 
        - develop - new features -> no deploy needed
    3. Setup Docker
        - Add versioning for main (DockerHub or JFrog)
    4. Setup GitHub project
        - Create stories
2. Setup SonarQube
3. Setup GitHub Action 
    - On every commit to develop
        - Compile every commit
    - On every MR
        - Run tests
    - On every push to main
        - Run build
        - Run tests
        - Deploy to Render
4. Setup Exception Handler
5. Room epic:
    - Create room
    - Update room
    - Read room
    - Delete room
6. Payment epic:
    - Create a payment
    - Update a payment
    - Read a payment
7. Consumption epic:
    - Create consumption 
    - Update consumption
    - Read consumption
    - Delete consumption
8. Setup Spring Security
9. Setup Spring HATEOAS
10. Reservation epic:
    - Create a reservation
    - Update a reservation
    - Read a reservation
    - Delete a reservation(soft)
11. User epic:
    - Create a user
    - Update a user
    - Read a user
    - Delete/ deactivate a user(soft)
12. File epic:
    - Create a file
    - Read a file
    - Delete a file
13. Email epic
    - Send email
    - Read email
14. Task epic
    - Create a task
    - Update a task
    - Read a task
    - Delete a task
15. Reservation Request epic
    - Create a request
    - Update a request
    - Read a request
16. Setup Prometheus and Grafana
17. Export epic:
    - Create export