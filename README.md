# HNG Stage 1 DevOps API

## Project Overview

This project is part of the **HNG Internship Stage 1 (DevOps Track)**.
It demonstrates the ability to:

-   Build a minimal backend API
-   Deploy it on a Linux server (VPS)
-   Configure **Nginx as a reverse proxy**
-   Ensure the service runs **persistently** using systemd
-   Serve clean, fast, and standards-compliant JSON responses

The API is intentionally simple. The focus of this task is **deployment,
reliability, and proper server configuration**.

------------------------------------------------------------------------

## Live Deployment

**Base URL:** https://plemz.duckdns.org/

------------------------------------------------------------------------

## Tech Stack

-   Backend Framework: FastAPI (Python)
-   Server: Ubuntu Linux Amazon EC2
-   Web Server: Nginx (Reverse Proxy)
-   Process Manager: systemd
-   Runtime: Uvicorn (ASGI server)

------------------------------------------------------------------------

## How to Run Locally

### 1. Clone Repository

git clone https://github.com/lems01/hng-stage1-devops-api 
cd hng-stage1-devops-api 

### 2. Install Dependencies

pip install fastapi uvicorn

### 3. Run the Application

uvicorn app:app --reload

App will be available at: http://127.0.0.1:8000

------------------------------------------------------------------------

## API Endpoints

### GET /

{"message": "API is running"}

### GET /health

{"message": "healthy"}

### GET /me

{ "name": "Peter Lemule", "email": "lemuleoluwatosin@gmail.com", "github":
"https://github.com/lems01" }

------------------------------------------------------------------------

## Deployment Architecture

Client → Nginx → FastAPI App → systemd

------------------------------------------------------------------------

## Author

Peter Lemule
lemuleoluwatosin@gmail.com\
https://github.com/lems01
