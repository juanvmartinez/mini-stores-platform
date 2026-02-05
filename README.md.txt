# Mini Stores Platform

A simplified commerce platform inspired by real-world store builders.

## Purpose
This project was created as a public code sample to demonstrate my approach to:
- Backend architecture in Go
- GraphQL API design
- Frontend state management with React Native
- Practical use of Postgres and Redis
- Clean and maintainable code

The focus is on clarity, structure, and real-world trade-offs rather than feature completeness.

## Tech Stack
### Backend
- Go
- GraphQL
- PostgreSQL
- Redis

### Frontend
- React Native (Expo)
- TypeScript
- Apollo GraphQL

### Infrastructure
- Docker
- Docker Compose

## Architecture Overview
The system is split into two main services:
- **Backend**: A Go-based GraphQL API responsible for business logic and data access.
- **Frontend**: A React Native application consuming the GraphQL API.

Redis is intended as a cache layer for frequently accessed product data.

## Project Structure
