# UP Vendas Clone - Replit Project

## Overview
This is a complete clone of the UP Vendas platform, a fintech solution for direct sales management with automatic payment splitting and commission distribution. Built with React, TypeScript, Vite, and Supabase.

## Project Structure
- **Frontend**: React + TypeScript + Vite (Port 5000)
- **Backend**: Supabase (PostgreSQL + Edge Functions)
- **UI**: shadcn-ui + Tailwind CSS
- **State**: React Query for data fetching

## Architecture
Multi-tenant system with 4 hierarchical levels:
1. Platform (Admin Master) - Manages all companies
2. Company/Brand (B2B Client) - Has products and resellers
3. Reseller/Consultant - Sells products and earns commissions
4. End Customer - Purchases products

## Key Features
- Automated multi-level commission calculation and distribution
- Payment links for resellers
- Financial management and withdrawal processing
- Multi-tenant branding and customization
- Order tracking and management

## Setup Requirements
### Environment Variables Needed
- `VITE_SUPABASE_URL`: Your Supabase project URL
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Your Supabase anonymous/publishable key

### Database Setup
1. Create a Supabase project
2. Run the migration file: `supabase/migrations/20251123174554_remix_migration_from_pg_dump.sql`
3. Deploy Edge Functions from `supabase/functions/` directory
4. Follow `SETUP_DATABASE.md` for test data creation

## Running the Project
The frontend dev server runs on port 5000 and is configured for Replit environment.

## Recent Changes
- 2024-11-24: Sales/POS System Implementation
  - ✅ **Complete sales functionality** for resellers
  - ✅ **Payment method selection** - PIX, Cartão ou Dinheiro
  - ✅ **Automatic stock management**:
    - Stock decrements automatically after sale
    - Real-time sync with Supabase database
    - Visual stock indicators (green when available, red when out)
  - ✅ **Order registration** in database
  - ✅ **Sell button** (shopping cart icon) on each product in "Minha Loja"
  - ✅ **Sales modal** with:
    - Product preview with image and details
    - Payment method selection with icons
    - Confirm/Cancel buttons
    - Stock validation before sale
  - ✅ Success notifications with updated stock count
  - ✅ Click on product card or use sell button to initiate sale

- 2024-11-24: Enhanced Store Page with Filters and Categories
  - ✅ **Click on entire product card** to open preview modal (not just image)
  - ✅ **Product filters** in available products section:
    - Search by product name or reference
    - Filter by category dropdown
    - Real-time results counter
  - ✅ **Products organized by category** in "Minha Loja" section
    - Automatic grouping with category headers
    - Product count per category
  - ✅ **Enhanced modal** with product details and accessibility improvements
  - ✅ Category badges on product cards
  - ✅ Empty state when no products match filters
  - ✅ Drag & drop and + button functionality fully preserved
  
- 2024-11-24: Replit Environment Setup Complete
  - ✅ Installed all npm dependencies
  - ✅ Fixed Vite HMR configuration for Replit proxy
  - ✅ Configured workflow for frontend on port 5000 with webview output
  - ✅ Set up deployment configuration (static build to dist/)
  - ✅ Connected Supabase with environment variables
  - ✅ Fixed allowedHosts configuration for Replit proxy
  
- 2024-11-24: Full Platform Activation + Store Builder Implementation
  - ✅ Enabled ALL Admin routes (Dashboard, Products, Orders, Resellers, Commissions, Analytics, Settings)
  - ✅ Enabled ALL Reseller routes (Dashboard, Products, Sales, Payment Links, Financial, Withdrawals, Store, Team)
  - ✅ **Implemented Complete Store Builder Interface** (/reseller/store)
    - Drag & drop functionality to add products to store
    - Click to add/remove products
    - Product cards showing image, name, reference, price, and stock
    - Real-time sync with Supabase products table
    - Save/load store configuration (localStorage)
    - Store summary with total products and catalog value
    - Empty state with clear instructions
  - ✅ **Implemented Admin Pages with Real Data**
    - Orders page with search, filters, and status badges
    - Commissions page with level tracking and payment status
    - Both pages handle gracefully when tables don't exist
  - ✅ Updated Index page with dual access selection (Admin + Reseller)
  - ✅ Updated AppSidebar with complete navigation menus for both roles
  - ✅ Configured Vite with `allowedHosts: true` to work with Replit's dynamic proxy URLs
  - ✅ Set up environment variables for Supabase connection
  - ✅ Created workflow for frontend dev server on port 5000
  - ✅ Configured deployment for static build (dist directory)
  - ✅ All dependencies installed via Bun

## Replit-Specific Configuration
### Vite Config (vite.config.ts)
- `server.host`: "0.0.0.0" (required for Replit)
- `server.port`: 5000 (exposed to public via Replit proxy)
- `server.allowedHosts`: true (allows all dynamic Replit domains)
- `server.hmr`: WebSocket secure protocol on port 443

### Environment Variables
Environment variables are stored in the shared environment:
- `VITE_SUPABASE_URL`: Supabase project URL
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Supabase anonymous key

### Deployment
Configured as static deployment:
- Build command: `bun run build`
- Output directory: `dist`
- Deployment type: static

## Technical Documentation
See `TECHNICAL_DOCS.md` for detailed technical information about:
- Database schema
- Edge Functions
- Commission system
- Payment integrations
- API documentation

## Integration Guide
See `INTEGRATION_GUIDE.md` for payment gateway integrations (Stripe, Mercado Pago, etc.)
