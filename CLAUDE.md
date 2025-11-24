# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Beaver is a Flashcards app for learning English phrases. The project consists of a frontend (FE) and a backend API.

## Architecture

- **fe/**: Next.js frontend application
- **api/**: Node.js + Express backend (to be implemented)
- **.claude/**: Claude AI configuration files
  - **plan.md**: Project specifications and architecture plan

## Frontend (fe/)

### Tech Stack
- **Next.js 16** with App Router
- **TypeScript**
- **Tailwind CSS 4** for styling
- **ESLint** for linting
- **Prettier** for code formatting

### Development Commands

```bash
cd fe
npm run dev         # Start development server (http://localhost:3000)
npm run build       # Build for production
npm run start       # Start production server
npm run lint        # Run ESLint
npm run format      # Format code with Prettier
npm run format:check # Check code formatting
```

### Configuration Files
- `eslint.config.mjs`: ESLint configuration with Next.js and Prettier integration
- `.prettierrc`: Prettier formatting rules
- `.prettierignore`: Files to exclude from Prettier
- `tailwind.config.ts`: Tailwind CSS configuration
- `tsconfig.json`: TypeScript configuration

## Backend (api/)

The API will use:
- **Node.js + Express**
- **TypeScript**
- **MySQL** (no ORM)
- **Clean Architecture**
- **Jest** for testing
- **ESLint** and **Prettier**

(To be implemented)

## Getting Started

1. Install frontend dependencies:
   ```bash
   cd fe && npm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```
