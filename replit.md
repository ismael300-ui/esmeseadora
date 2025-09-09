# Overview

This is a modern SMS messaging application built with a React frontend and Express.js backend, designed to send and manage SMS messages. The application features a dual-mode operation - it can run in simulation mode for development/testing or connect to real SMS services like Twilio for production use. The system includes a comprehensive dashboard for sending messages, tracking delivery statistics, and managing SMS operations with proper form validation and user feedback.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The frontend is built using **React 18** with **TypeScript** and follows a modern component-based architecture:

- **Build System**: Vite for fast development and optimized production builds
- **UI Framework**: Shadcn/ui components built on Radix UI primitives for consistent, accessible design
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management and API interactions
- **Form Handling**: React Hook Form with Zod validation for type-safe form validation
- **Routing**: Wouter for lightweight client-side routing
- **Icons**: Lucide React for consistent iconography

The component structure follows atomic design principles with reusable UI components in `/client/src/components/ui/` and page-specific components organized by feature.

## Backend Architecture

The backend uses **Express.js** with TypeScript in a RESTful API design:

- **Runtime**: Node.js with ES modules
- **API Structure**: RESTful endpoints under `/api/` prefix
- **Request Handling**: Express middleware for JSON parsing, URL encoding, and request logging
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes
- **Development**: Custom Vite integration for seamless full-stack development

The server implements a clean separation between routes (`/server/routes.ts`), storage layer (`/server/storage.ts`), and server configuration (`/server/index.ts`).

## Data Storage Solutions

The application uses a **dual storage approach**:

- **Database**: PostgreSQL with Drizzle ORM for production data persistence
- **In-Memory Storage**: MemStorage class for development and testing scenarios
- **Schema Management**: Shared TypeScript schemas between frontend and backend using Zod for validation

Database schema includes:
- `sms_messages` table for message records and delivery tracking
- `sms_stats` table for aggregated statistics and analytics
- `users` table for authentication (structure defined but not implemented)

## Authentication and Authorization

The application structure includes user authentication schemas but the current implementation focuses on SMS functionality. The authentication system is designed to be implemented with:
- User registration/login endpoints
- Session-based or JWT token authentication
- Protected routes and middleware

## External Service Integrations

**SMS Service Integration**:
- **Twilio Integration**: Production SMS delivery through Twilio API
- **Dual Mode Operation**: Automatic fallback to simulation mode when Twilio credentials are not configured
- **Environment-Based Configuration**: Uses environment variables for API credentials and phone numbers

**Database Integration**:
- **Neon Database**: Serverless PostgreSQL integration via `@neondatabase/serverless`
- **Connection Management**: Database URL configuration through environment variables
- **Migration Support**: Drizzle Kit for database schema migrations

**Development Tools**:
- **Replit Integration**: Custom plugins for development environment optimization
- **Error Tracking**: Runtime error overlay for development debugging
- **Hot Module Replacement**: Vite HMR for rapid development iteration

The architecture supports both development and production environments with graceful degradation when external services are unavailable, making it suitable for demonstration and production deployment scenarios.