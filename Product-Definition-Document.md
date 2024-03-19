# 1. Introduction

Sequelizer is a modern web UI (Under Development) for managing and querying the two popular RDBMSes in MySQL and PostgreSQL. With its release, we aim to improve developer experience with MySQL and PostgreSQL during local development and for testing/staging/production environments as a self hosted solution through docker/kubernetes or just plain old VMs.

# 2. Project Overview

This project seeks to address the growing need for a modern, user-friendly and fast open-source GUI solution for MySQL and PostgreSQL databases. Unlike Desktop apps which bring about security challenges in terms of access from outside the database network, Sequelizer will be a web UI that can be hosted within the organizations network. While the current Web UIs for MySQL or PostgreSQL are extremely dated, we want to make sure that Sequelizer follows good design and UX principles. The project aims at helping developers easily interact with SQL databases locally or in a remote environment with ease while administrators feel at ease that devs can do the needful without sharing the database credentials.

# 3. Target User Community

* Developers can use this product to access locally or personally hosted databases for personal or professional use
* Database admins can use this product to run ad-hoc queries, check database/tables/views metadata quickly and also to create and provide access to data sources to users within the org
* Infra/Security teams can set up Sequelizer to make sure that sequel data sources are accessed from within the same network as the databases

# 4. Features and Functionalities

**Key Features**:
* Database connection management
* SQL query execution and result visualization
* Database object management (tables, views, indexes)
* Importing and exporting data
* Query optimization tools

# 5. Contribution Guidelines

Community members are encouraged to contribute to the project by submitting feature requests, bug reports, and code contributions via GitHub.
Detailed guidelines for contributing are available in the project's repository.

# 6. Development Roadmap

**Milestone 1** (3 months): Create MySQL data-sources, users and groups to manage the project. Check/Create Database/Tables and their metadata, Browse Table and Views Content with filters and run ad-hoc Queries on the data-sources for MySQL only. Create/Modify Users and Permissions of MySQL users
**Milestone 2** (6 months): Create PostgreSQL data-sources, Check/Create Database/Tables and their metadata, Browse Table and Views Content with filters and run ad-hoc Queries on the data-sources on PostgreSQL. Create/Modify Users and Permissions of PostgreSQL users
**Milestone 3** (12 months): Import and Export Data Into and From the databases. Optimization and refinement based on community feedback and usage data.

# 7. Technical Considerations

The Front End will be developed using React + NextJS. The idea is to spend limited time bootstrapping the applications. Styling will be done using Tailwind CSS and we shall use ShadCN UI for most components. The API backend will be built in Golang as it offers significant libraries like SQL query parsers and libraries for importing and exporting data from and into the databases.

# 8. Licensing and Legal Considerations

The project will be licensed under the MIT License to promote openness and flexibility in usage and distribution.
Contributors will retain copyright ownership of their contributions, with contributions subject to the project's licensing terms.

# 9. Community Engagement

Communication channels will include a dedicated Slack workspace, GitHub discussions, and regular community meetings.

# 10. Governance Model

Decision-making within the project will follow a consensus-based model, with input from core contributors and maintainers.
Dispute resolution procedures will be established to address conflicts and disagreements within the community.

# 11. Funding and Sustainability

Funding is not a very critical goal for this project and we are hoping to develop the initial 3 roadmap releases without the need for any funding. However, we may consider external funding in case the app becomes very popular and needs to be sustained for a large community of people.
