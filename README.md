# Taskr - Task management application

A full-stack task management application built with **Angular** for the frontend and **Spring Boot** for the backend.

## Repository Structure

This repository is organized as a monorepo:
* [**Server (`/taskr-server`)**](./taskr-server/README.md): Spring Boot REST API handles data persisitence, business logic, and security.
* [**Client (`/taskr-client`)**](./taskr-client/README.md): Angular single-page application handling the user interface and state management.

### Prerequisites
* Java 17 or higher
* Node.js (v18+ recommended) & npm
* Angular CLI (`npm install -g @angular/cli`)

### Running the Whole App
1. **Start the Server:** Navigate to `/taskr-server` and follow its README to boot up the API server (Port 8080).
2. **Start the Client** Navigate to `/taskr-client` and follow its README to spin up the dev server (Port 4200).
