# M.L.Nyuwa's Technologies (Pty) Ltd --- Company Website

A modern website project for **M.L.Nyuwa's Technologies (Pty) Ltd**, an
information technology solutions company based in Protea Glen, Soweto,
South Africa.

The project is being developed as a learning and business platform using
**HTML, CSS, JavaScript, Java, Spring Boot and MySQL**.

## Project goals

The website will introduce the company, present its IT services,
showcase projects and allow prospective clients to contact the business.

Planned service areas include:

-   **Software design and development:** websites, web applications,
    mobile applications and custom business systems.
-   **IT support and consulting:** technical support, troubleshooting
    and technology advice.
-   **Networking solutions:** LAN/WAN setup, Wi-Fi configuration and
    network support.
-   **Internet and connectivity services:** managed connectivity and
    internet-related solutions, subject to the relevant South African
    regulatory requirements.
-   **Smart home and IoT solutions:** smart lighting, sensors,
    automation and connected devices.
-   **Cloud solutions:** cloud setup, hosting guidance, storage and
    infrastructure support.
-   **Cybersecurity:** security awareness, basic protection, risk
    assessment and authorised security services.

> **Project status:** Work in progress. Some services and features are
> planned and should not be considered currently available until they
> have been implemented and the business has met any applicable legal,
> regulatory and technical requirements.

## Technology stack

### Frontend

-   HTML5
-   CSS3
-   JavaScript

### Backend

-   Java
-   Spring Boot
-   Spring Web (REST APIs)
-   Spring Data JPA / Hibernate
-   Bean Validation
-   Maven

### Database

-   MySQL

## Planned website features

-   Home, About, Services, Portfolio and Contact sections/pages
-   Responsive layout for desktop, tablet and mobile
-   Service cards and project gallery
-   Contact form connected to a Java REST API
-   MySQL storage for customer enquiries
-   Admin area for managing enquiries (planned)
-   Secure authentication and role-based access (planned)

## Project structure

``` text
mlnyuwa-tech/
├── index.html
├── about.html
├── services.html
├── portfolio.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
├── videos/
└── backend/
    └── (Spring Boot application)
```

Your actual folder names may differ as the project develops.

## Getting started

### 1. Clone the repository

``` bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the URL with your GitHub repository URL.

### 2. Run the frontend

Open `index.html` in a browser, or open the project in Visual Studio
Code and use the Live Server extension.

Keep the `css`, `js`, `images` and `videos` folders in the locations
referenced by your HTML files.

### 3. Configure the Java backend

Open the Spring Boot backend folder in IntelliJ IDEA or another Java
IDE.

Create a MySQL database:

``` sql
CREATE DATABASE mlnyuwa_db;
```

Configure the database connection in
`src/main/resources/application.properties`. For local development, set
the database URL, username and password using your own local values. Do
not commit real passwords or other secrets to GitHub.

Example configuration:

``` properties
spring.datasource.url=jdbc:mysql://localhost:3306/mlnyuwa_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
```

Set the `DB_USERNAME` and `DB_PASSWORD` environment variables before
starting the backend. Confirm that the required dependencies are
included in `pom.xml`.

Run the Spring Boot application from your IDE or with the Maven wrapper:

``` bash
./mvnw spring-boot:run
```

On Windows:

``` powershell
.\mvnw.cmd spring-boot:run
```

The backend will normally be available at `http://localhost:8080`.

If the contact API has been implemented, its endpoint is intended to be:

``` text
POST http://localhost:8080/api/contact
```

The frontend form and backend endpoint must both be configured before
contact submissions will work.

## Development notes

-   This repository is an ongoing project. Features may change as
    development continues.
-   Use sample data while testing; do not publish customers' personal
    information.
-   Validate all incoming data on the backend.
-   Before deployment, configure production secrets, HTTPS, database
    backups, access controls and appropriate privacy notices.
-   Services such as internet access provision, security installations
    and regulated cybersecurity work may require licences,
    registrations, permissions or qualified providers in South Africa.
    Confirm the requirements before offering those services.

## Contributing

This is currently a learning and company website project. Suggestions,
bug reports and improvements are welcome. Please describe the change
clearly and test it before submitting a pull request.

## Contact

**M.L.Nyuwa's Technologies (Pty) Ltd**\
Protea Glen, Soweto, South Africa\
Phone: 075 321 1634\
Email: manyuwa2@gmail.com

## License

This project is licensed under the **MIT License**. You are free to use,
copy, modify, merge, publish, distribute, sublicense and/or sell copies
of the software, provided that the copyright and permission notice are
included in all copies or substantial portions of the software.

See the [LICENSE](LICENSE) file for the full licence text.