# Overview

This is an advanced attendance tracking system built as a full-stack web application using Express.js for the backend and React for the frontend. The system implements secure QR code-based attendance marking with JWT authentication, biometric verification through selfie capture, geolocation tracking, and blockchain-inspired ledger recording. It features role-based interfaces for teachers (QR code generation) and students (attendance marking) along with a comprehensive dashboard for analytics and management.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing (lightweight React router)
- **UI Library**: Shadcn/UI components built on Radix UI primitives with Tailwind CSS
- **State Management**: TanStack Query (React Query) for server state management
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **Code Structure**: Component-based architecture with shared UI components in `/client/src/components/ui/`

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: JWT tokens for secure QR code generation and validation
- **API Design**: RESTful endpoints with centralized error handling
- **File Structure**: Separation of concerns with `/server/routes.ts` for API logic and `/server/storage.ts` for data access

## Database Design
- **Database**: PostgreSQL (configured for production, with in-memory storage fallback for development)
- **Schema**: Three main entities - Users, Attendance records, and Ledger entries
- **ORM**: Drizzle with automatic UUID generation and timestamp tracking
- **Migrations**: Drizzle Kit for database schema management

## Security Features
- **QR Code Security**: JWT tokens with configurable expiration times (default 30 seconds)
- **Geolocation Verification**: Campus boundary checking using Haversine distance calculation
- **Blockchain-Inspired Ledger**: Cryptographic hashing of attendance records for integrity
- **Biometric Verification**: Selfie capture capability for identity confirmation

## Core Features Implementation
- **Teacher Interface**: QR code generation with automatic rotation, lecture management, real-time attendance monitoring
- **Student Interface**: QR scanner, selfie capture, geolocation tracking, manual token entry
- **Dashboard**: Analytics charts, attendance table with filtering, statistics overview, CSV export
- **Real-time Updates**: Periodic data refresh using React Query intervals

## Development Tools
- **Build System**: Vite with TypeScript compilation and React Fast Refresh
- **Development**: Hot module replacement, runtime error overlay, development banners (Replit-specific)
- **Code Quality**: TypeScript strict mode, ESLint configuration through Shadcn/UI setup
- **Package Management**: npm with lock file for dependency consistency

# External Dependencies

## Core Framework Dependencies
- **@neondatabase/serverless**: PostgreSQL database connectivity for serverless environments
- **drizzle-orm**: Type-safe ORM for database operations
- **drizzle-kit**: Database migration and schema management tool
- **express**: Web application framework for Node.js backend
- **jsonwebtoken**: JWT token generation and validation for QR code security

## Frontend UI Dependencies
- **@radix-ui/***: Comprehensive set of headless UI components (30+ components)
- **@tanstack/react-query**: Server state management and caching
- **tailwindcss**: Utility-first CSS framework
- **wouter**: Lightweight routing library for React
- **chart.js**: Data visualization library for analytics charts
- **qrcode**: QR code generation library

## Development Dependencies
- **vite**: Build tool and development server
- **typescript**: Type checking and compilation
- **@vitejs/plugin-react**: React integration for Vite
- **@replit/vite-plugin-***: Replit-specific development enhancements

## Camera and Media Dependencies
- **Browser APIs**: MediaDevices API for camera access (selfie capture and QR scanning)
- **Canvas API**: Image processing and QR code rendering
- **Geolocation API**: Location tracking for campus boundary verification

## Styling and Theming
- **class-variance-authority**: Utility for creating variant-based component APIs
- **clsx**: Utility for constructing className strings conditionally
- **tailwind-merge**: Utility for merging Tailwind CSS classes