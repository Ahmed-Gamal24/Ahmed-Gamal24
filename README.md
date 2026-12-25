# Ahmed Gamal

**Backend & Systems Engineering · Open Source**

I build software across the full backend lifecycle: domain modeling, API design, access control, database migrations, automated testing, and deployment. My work includes a medication platform used by **40+ beta users** and contributions to **Debian / FOSSology through Google Summer of Code 2025**.

My strongest experience is in **Java, Spring Boot, PostgreSQL, and Linux**, complemented by C++ systems projects and application interface development.

[LinkedIn](https://www.linkedin.com/in/ahmed-gamal4/) · [Email](mailto:ahmed.gamal9541@gmail.com) · [Portfolio](https://github.com/Ahmed-Gamal24/portfolio)

## Engineering work

### Dawak — Medication Management Platform

Built and deployed the backend for a medication app supporting patients, caregivers, and doctors. The work covers the application’s data model, security boundaries, API behavior, and deployment on Azure.

- **Access control:** Implemented Spring Security / OAuth2 authentication and consent-based access to patient records.
- **Data integrity:** Managed PostgreSQL schema changes through 19 Flyway migrations.
- **Verification:** Developed automated tests covering backend behavior, with GitHub Actions configured to run against PostgreSQL 14 and 18.
- **Deployment:** Containerized the backend with Docker and deployed it on an Azure VM for a beta used by 40+ users.

**Java 21 · Spring Boot · PostgreSQL · Spring Security · Flyway · Docker · Azure · GitHub Actions**

[Source code](https://github.com/Ahmed-Gamal24/smart-medication-system) · [Android beta](https://ahmed-gamal24.github.io/dawak-app/) · [Technical documentation](https://github.com/Ahmed-Gamal24/smart-medication-system/blob/main/docs/README.md)

### Google Summer of Code 2025 — Debian / FOSSology

Worked on adapting FOSSology’s build and dependency setup for Debian packaging, replacing bundled PHP dependencies with system packages.

- Packaged **29 PHP libraries** and filed the corresponding Intent to Package reports on Debian BTS.
- Migrated the Debian packaging build from Make to **CMake**.
- Implemented a **PSR-4 autoloader** to support system-package installations without Composer’s autoloader.
- Verified package builds and installation in clean Docker containers, and documented the build, installation, and troubleshooting workflow.

[Project report](https://github.com/Ahmed-Gamal24/GSoC2025) · [Submitted merge request](https://salsa.debian.org/fossology-team/fossology/-/merge_requests/31)

## Further work

| Project | Engineering focus |
| --- | --- |
| [Low-Level Memory Manager](https://github.com/Ahmed-Gamal24/LowLevel-Memory-Manager) | C++ allocation tracking, lifetime-based grouping, bookmark-based leak detection, and corruption checks |
| [Soccer Game AI](https://github.com/Ahmed-Gamal24/Soccer-Game-AI) | C++ / SDL2 simulation with finite state machines for player and goalkeeper behavior, following Buckland’s game AI architecture |
| [Library Management System](https://github.com/Ahmed-Gamal24/library-management-system) | Spring Boot REST API with search, pagination, validation, documented endpoints, and borrowing rules |

<details>
<summary>Earlier front-end projects</summary>

HTML/CSS implementations exploring interface layout and visual interactions:

- [Nitro — Business Landing Page](https://github.com/Ahmed-Gamal24/nitro-landing-page)
- [Creative Portfolio](https://github.com/Ahmed-Gamal24/creative-portfolio-html-css)
- [Shopping Store](https://github.com/Ahmed-Gamal24/shopping-store-html-css)

</details>

## Technical foundation

- **Backend:** Java, Spring Boot, Spring Data JPA, REST APIs, Spring Security, OAuth2
- **Data:** PostgreSQL, Microsoft SQL Server, SQL, Flyway
- **Systems:** C++, Linux, memory management, object-oriented design
- **Delivery:** Docker, GitHub Actions, Azure VM, Git, OpenAPI, Postman
- **Interfaces:** HTML, CSS

**AWS Certified Cloud Practitioner** · Computer Engineering at Menoufia University, expected January 2028 · Cairo, Egypt
