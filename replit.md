# Roblox Catalog Proxy

## Overview

This is a Roblox Catalog Proxy service built with Express.js and React. The application serves as a middleware between Roblox games and the Roblox catalog API, providing cached access to catalog data with authentication and monitoring capabilities. The proxy is designed to overcome HttpService limitations in Roblox games by providing a trusted intermediary that can make requests to Roblox's internal APIs and return formatted JSON responses.

The system includes a comprehensive dashboard for monitoring API usage, cache performance, and server statistics, along with API documentation and testing tools.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React 18** with TypeScript for the client application
- **Vite** as the build tool and development server with hot module replacement
- **Tailwind CSS** with **shadcn/ui** components for styling and UI consistency
- **TanStack Query** for server state management and caching
- **Wouter** for client-side routing
- Component-based architecture with reusable UI elements
- Theme support (dark/light mode) with CSS custom properties

### Backend Architecture
- **Express.js** server with TypeScript
- RESTful API design with CORS support
- In-memory storage implementation with interface for future database integration
- Middleware-based request logging and error handling
- Proxy endpoint for Roblox catalog API with caching and rate limiting
- Environment-based configuration for secrets and API keys

### Database Schema
- **Drizzle ORM** with PostgreSQL configuration
- Three main tables:
  - `request_logs`: API request tracking with timestamps and performance metrics
  - `cache_entries`: Key-value cache storage with TTL support
  - `server_stats`: Performance monitoring data
- UUID primary keys with automatic generation
- Timestamp tracking for all operations

### API Design
- `/` - Health check endpoint
- `/catalog` - Proxy endpoint for Roblox catalog with authentication
- `/api/overview` - Server statistics and performance metrics
- `/api/logs` - Request logging data
- `/api/cache/stats` - Cache performance statistics
- `/api/cache` - Cache management (clear operations)

### Security & Authentication
- API key-based authentication using environment variables
- CORS configuration for cross-origin requests
- Request validation and sanitization
- Environment variable protection for sensitive data

### Performance & Caching
- In-memory caching system with configurable TTL
- Request response time tracking
- Cache hit/miss ratio monitoring
- Automatic cache cleanup and management

### Development & Deployment
- **Node.js 18** runtime environment
- **Replit** deployment platform with specific optimizations
- Development hot reload with Vite plugins
- Build process combining client and server bundles
- Environment-specific configuration management

### Monitoring & Analytics
- Real-time server statistics dashboard
- Request logging with status codes and response times
- Cache performance metrics and visualization
- API testing interface with request/response inspection

## External Dependencies

### Core Framework Dependencies
- **Express.js** - Web server framework
- **React 18** - Frontend framework
- **TypeScript** - Type safety and development experience
- **Vite** - Build tool and development server

### Database & ORM
- **Drizzle ORM** - Type-safe database operations
- **@neondatabase/serverless** - PostgreSQL serverless driver
- **connect-pg-simple** - PostgreSQL session store

### UI & Styling
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Headless UI components
- **shadcn/ui** - Pre-built component library
- **Lucide React** - Icon library

### State Management & Data Fetching
- **TanStack Query** - Server state management
- **React Hook Form** - Form state management
- **Zod** - Schema validation

### Development Tools
- **Replit Plugins** - Development environment integration
- **ESBuild** - Fast JavaScript bundler
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

### Utility Libraries
- **date-fns** - Date manipulation
- **clsx** - Conditional CSS classes
- **class-variance-authority** - Component variant management
- **nanoid** - Unique ID generation