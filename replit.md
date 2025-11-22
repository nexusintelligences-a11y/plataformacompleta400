# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It provides an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## Recent Changes (November 22, 2025)
**GitHub Import Setup Completed:**
- ✅ Project successfully imported from GitHub
- ✅ All dependencies installed (npm install --legacy-peer-deps)
- ✅ PostgreSQL database configured and schema synced
- ✅ JWT_SECRET environment variable set
- ✅ Development workflow configured (npm run dev on port 5000)
- ✅ Vite configured for Replit environment with allowedHosts: all
- ✅ Deployment configured for VM with build and run scripts
- ✅ .gitignore file created for Node.js project
- ✅ Application tested and running successfully
- ✅ Login page loads correctly with "Nexus Intelligence" branding
- ✅ Multi-tenant architecture working as expected

**Previous Changes:**
**Multi-Tenant Isolation Validation:**
- ✅ Verificado e validado isolamento multi-tenant completo implementado conforme guia de segurança
- ✅ Middleware centralizado `requireTenant.ts` aplicado em todas as rotas protegidas
- ✅ Background jobs (`automationManager.ts`) buscando tenants dinamicamente do PostgreSQL
- ✅ Sistema sem fallbacks para credenciais compartilhadas - hard-fail quando credenciais ausentes
- ✅ Validação defensiva implementada em todas as funções de cache (6 funções)
- ✅ Middleware de autenticação usando sessão em desenvolvimento (formato: `dev-{email}`)
- ✅ Frontend testado e funcionando corretamente com login e isolamento por tenant
- ✅ Logs confirmam criação de tenants isolados: `🔐 [MULTI-TENANT] Tenant isolado criado para: {email}`

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing within specific modules (e.g., Formulários Platform).
-   **UI/UX:** Supports PWA installation, push notifications, and biometric authentication. Automatically adapts UI for mobile vs. desktop.

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation where each login/dashboard is 100% independent.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering on all queries and configurations. Uses unique `tenantId` per email login and hard-fails for missing tenant credentials to prevent data leakage. Hash-based mock data generation ensures tenant-specific data for development.
-   **CPF Compliance Consultant System:** Employs a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking.

**Deployment & Development:**
-   **Environment:** Node.js 20 on Replit with built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries, utilizing an intelligent cache system.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **Required Environment Variables:** `JWT_SECRET`, `SESSION_SECRET` (auto-configured by Replit), `DATABASE_URL` (auto-configured by Replit), `SUPABASE_MASTER_URL`, `SUPABASE_MASTER_SERVICE_ROLE_KEY`, `CHAVE_TOKEN` (BigDataCorp API key), `TOKEN_ID` (BigDataCorp token ID), `ENCRYPTION_KEY` (AES-256 for CPF data).