# DOB Performance Tracker

## Overview
A secure performance tracking application for DOB team members with monthly rankings and analytics. The application allows teams to track content performance, manage employee data, and monitor workflow progress.

## Tech Stack
- **Frontend**: React 18 with TypeScript, Vite
- **Backend**: Express.js with TypeScript
- **UI Framework**: Tailwind CSS with shadcn/ui components
- **State Management**: TanStack Query (React Query)
- **Routing**: Wouter
- **Data Storage**: LocalStorage (client-side)
- **External APIs**: YouTube Data API v3 (via googleapis)

## Project Structure
```
.
├── client/               # Frontend React application
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # UI components (shadcn/ui)
│   │   ├── contexts/    # React contexts (Auth)
│   │   ├── hooks/       # Custom React hooks
│   │   ├── lib/         # Utility functions
│   │   └── pages/       # Application pages/routes
│   └── index.html       # HTML entry point
├── server/              # Backend Express server
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API routes
│   ├── vite.ts          # Vite dev server setup
│   ├── youtube.ts       # YouTube API integration
│   └── storage.ts       # Storage interface
└── shared/              # Shared TypeScript types/schemas
    └── schema.ts        # Zod validation schemas

```

## Features
- **Authentication System**: Login with user ID and password, IP-based access restrictions
- **Performance Dashboard**: Track content performance with views, reach, and engagement
- **Voice Artist Portal**: Dedicated section for voice artists
- **Attendance Tracking**: Monitor team attendance with auto-late detection, manual time adjustment, and comprehensive summary reports
- **Work Flow Management**: Track content production workflow with assignee ("For") field
- **Video Upload Time Tracking**: Monitor upload schedules
- **Employee Data Management**: Admin-only employee information
- **Jela Reporter Data**: Admin-only reporter data
- **Rankings**: Admin-only performance rankings
- **Admin Panel**: Administrative settings with Super Moderator creation and IP Access Control
- **YouTube Integration**: Fetch video information via YouTube API

## Development Setup
1. Dependencies are managed via npm
2. TypeScript configuration is in `tsconfig.json`
3. Vite configuration is in `vite.config.ts`
4. Tailwind CSS configuration is in `tailwind.config.js`

## Running the Application
- **Development**: `npm run dev` (runs on port 5000)
- **Build**: `npm run build`
- **Preview**: `npm run preview`

## Deployment
- Configured for Replit Autoscale deployment
- Build step: `npm run build`
- Run command: `tsx server/index.ts`
- Serves both API and frontend on port 5000

## Environment Variables
- `PORT`: Server port (default: 5000)
- `NODE_ENV`: Environment (development/production)
- YouTube API credentials are managed via Replit connectors

## Key Dependencies
- React, React DOM, React Router (wouter)
- Express.js
- TypeScript, tsx
- Vite, @vitejs/plugin-react
- Tailwind CSS, PostCSS, Autoprefixer
- Radix UI components
- TanStack Query
- Zod for validation
- googleapis for YouTube API
- xlsx for Excel export functionality

## Recent Changes (October 29, 2025)

### Voice Artist Bill Privacy Enhancement
- **Admin-Only Bill Visibility**: Bill amounts are now restricted to admin users only
  - "Bill" column in Voice Artist Work Records table hidden from non-admin users
  - Estimated bill preview when adding work entries visible only to admins
  - Voice Artist Bill tab already restricted to admin users
  - Non-admin users can still view and enter work records but without seeing billing amounts

### Voice Artist Setup Privacy Enhancement
- **Admin-Only Artist Details**: Voice artist list now restricted to admin users only
  - Voice Artists table (showing names, phones, rates, notes) visible only to admins
  - Non-admin users see "Only administrators can view voice artist details" message
  - Add New Voice Artist form already restricted to admin users
  - Non-admin users can still add work entries by selecting from artist dropdown in Work Entry tab

### Work Flow Notes Enhancement
- **Team Notes Update**: Added both "To:" and "For:" fields in note creation
  - Notes now support separate "To" and "For" person fields
  - Updated Note interface to include both fields
  - Create form includes both "To:" and "For:" input fields
  - Note display shows both fields prominently
  - Edit dialog updated to allow editing both fields
  - Validation requires all three fields (To, For, Message)

### Fresh GitHub Import - Replit Setup Completed
- **GitHub Import**: Successfully cloned and configured fresh project for Replit environment
- **Dependencies**: Installed all npm dependencies (446 packages)
- **Workflow Configuration**: Set up Server workflow running `npm run dev` on port 5000
- **Development Server**: Express + Vite dev server running successfully
- **Frontend Verification**: React application loads properly with login page visible
- **Deployment Configuration**: Configured Autoscale deployment
  - Build command: `npm run build`
  - Run command: `tsx server/index.ts`
- **Git Configuration**: Created .gitignore file for Node.js project
- **Server Configuration**: Pre-configured for Replit environment:
  - Host: 0.0.0.0 (frontend accessible via proxy)
  - Port: 5000 (required for Replit)
  - Vite allowedHosts: true (proxy support enabled)
  - HMR configured for WSS on port 443
- **LSP Status**: All TypeScript errors resolved after dependency installation

## Notes
- The application uses localStorage for client-side data persistence
- YouTube API integration requires proper Replit connector setup
- Admin features require admin role authentication
- Super Moderators have granular permissions defined per module
- IP Access Control uses ipapi.co API for real-time IP verification
- Permission system supports both new granular permissions and legacy permission strings
- Hot Module Replacement (HMR) is enabled for development

## User Roles & Permissions
- **Admin**: Full access to all features and settings
- **Super Moderator**: Granular permissions per module (configurable by admin)
- **Moderator**: Can add and edit content (no delete or admin access)
- **User**: Basic viewing permissions
