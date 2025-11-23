# Gaming Price Comparison Platform

## Overview

This is an automated gaming price comparison platform that tracks prices across Swedish retailers (Webhallen, Inet, Elgiganten) for gaming peripherals and hardware. The system automatically scrapes product prices every 3 hours, calculates discounts, and presents the best deals to users through a modern web interface.

The platform focuses on gaming keyboards, mice, monitors, PCs, and headsets, providing real-time price tracking, deal highlighting, and multi-retailer comparison in a clean, gaming-oriented design.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript using Vite as the build tool

**UI Component Library**: shadcn/ui (Radix UI primitives) - A comprehensive set of accessible, unstyled components built on Radix UI primitives, styled with Tailwind CSS. Provides pre-built components like cards, dialogs, dropdowns, and form controls.

**Styling Approach**: Tailwind CSS with custom design system
- Custom CSS variables for theming (light/dark mode support)
- Design tokens defined in `index.css` for colors, spacing, and shadows
- Typography system using Inter (primary) and Space Grotesk (display/headings) fonts
- Gaming-oriented visual language inspired by PCPartPicker, CamelCamelCamel, and Slickdeals

**Routing**: wouter - A minimalist client-side router (~1KB)

**State Management**: 
- @tanstack/react-query for server state and API data fetching
- Local component state with React hooks for UI interactions
- Custom query client configured with infinite stale time and disabled automatic refetching

**Key Frontend Features**:
- Product cards with discount badges and store logos
- Deal highlight cards for featured promotions
- Filter sidebar for categories, stores, price ranges, and minimum discount
- Hero section with search functionality
- Responsive navigation with mobile menu support
- Real-time deal counter and live update indicators

### Backend Architecture

**Runtime**: Node.js with Express.js framework

**Language**: TypeScript (ESNext modules)

**API Design**: REST API with the following endpoints:
- `/api/categories` - List all product categories
- `/api/stores` - List all supported retailers
- `/api/products/deals` - Get all products with current prices
- `/api/deals/top` - Get top deals by discount percentage
- `/api/deals/live` - Get currently active deals

**Request/Response Flow**:
- JSON-based communication
- Express middleware for request logging with timestamps
- Body parsing with raw body capture for webhooks/integrations
- CORS and security handled at middleware level

**Business Logic**:
- Storage abstraction layer (`server/storage.ts`) providing interface for all database operations
- Automated deal calculation (discount percentages, price drops, best deals per category)
- Product normalization and deduplication across stores

**Scheduled Tasks**:
- Cron job system (`server/cron.ts`) using node-cron
- Scheduled scraping every 3 hours (`0 */3 * * *`)
- Initial data seeding with demo products on startup

### Data Storage

**Database**: PostgreSQL via Neon serverless
- Serverless connection pooling with @neondatabase/serverless
- WebSocket-based connection for edge compatibility

**ORM**: Drizzle ORM
- Type-safe query builder
- Schema-first approach with TypeScript types automatically generated
- Migration system via drizzle-kit

**Schema Design**:
```
categories (id, name, slug)
├─ products (id, name, categoryId, imageUrl, createdAt)
   ├─ prices (id, productId, storeId, currentPrice, originalPrice, discountPercentage, stockStatus, productUrl, lastUpdated)
   └─ priceHistory (id, productId, storeId, price, recordedAt)

stores (id, name, logoUrl, website)
```

**Key Design Decisions**:
- UUID primary keys generated via `gen_random_uuid()`
- Decimal precision for prices (10 digits, 2 decimal places)
- Cascade deletion from products to prices/history
- Separate price history table for trend analysis
- Stock status as text enum (in_stock, low_stock, out_of_stock)

### Web Scraping System

**Scraping Library**: Cheerio (jQuery-like HTML parsing)

**HTTP Client**: Axios with custom headers and timeouts

**Supported Retailers**:
- Webhallen (`server/scrapers/webhallen.ts`)
- Inet (`server/scrapers/inet.ts`)
- Elgiganten (`server/scrapers/elgiganten.ts`)

**Scraping Architecture**:
- Modular scraper design - each store has isolated scraping logic
- Centralized orchestration in `server/scrapers/index.ts`
- Category-based scraping (searches for "gaming keyboard", "gaming mouse", etc.)
- User-agent rotation to mimic browser requests
- 10-second timeout per request
- Error handling with graceful degradation

**Data Extraction**:
- Product name, current price, original price (for discount calculation)
- Product images, URLs, and stock status
- Store-specific CSS selectors (currently placeholder selectors requiring implementation)

**Rate Limiting & Ethics**:
- Scheduled execution prevents overwhelming target servers
- Configurable delay between requests (currently 3-hour intervals)
- Respects robots.txt (noted in comments but not actively implemented)

**Price Update Flow**:
1. Scraper fetches product data from retailer
2. Product normalized and matched against existing database entries
3. New price record created with discount calculation
4. Price history entry logged for trend tracking
5. Stock status updated

**Note**: Current scraper selectors are placeholders. Production deployment requires updating CSS selectors to match actual retailer HTML structures.

## External Dependencies

### Third-Party Services

**Database**: Neon PostgreSQL
- Serverless PostgreSQL database
- WebSocket-based connections
- Requires `DATABASE_URL` environment variable
- Schema managed via Drizzle ORM migrations

**Web Scraping Targets**:
- Webhallen.com (Swedish gaming/electronics retailer)
- Inet.se (Swedish computer/gaming hardware)
- Elgiganten.se (Swedish electronics chain)

### Development Tools

**Replit Integration**:
- `@replit/vite-plugin-runtime-error-modal` - Development error overlay
- `@replit/vite-plugin-cartographer` - Code navigation
- `@replit/vite-plugin-dev-banner` - Development environment indicator

**Build Tools**:
- Vite for frontend bundling
- esbuild for backend production build
- TypeScript compiler for type checking
- PostCSS with Tailwind CSS and Autoprefixer

### Key Libraries

**Frontend**:
- React 18+ (UI framework)
- @tanstack/react-query (server state management)
- wouter (routing)
- Radix UI primitives (accessible components)
- class-variance-authority & clsx (conditional styling)
- date-fns (date formatting)
- Lucide React (icon library)

**Backend**:
- Express.js (web framework)
- Drizzle ORM (database toolkit)
- Zod (schema validation)
- node-cron (scheduled tasks)
- Cheerio (HTML parsing)
- Axios (HTTP client)

**Session Management**:
- connect-pg-simple (PostgreSQL session store for Express)
- Enables session persistence across server restarts

### Font Dependencies

**External Fonts** (loaded via Google Fonts):
- Inter (400, 500, 600, 700 weights) - Primary UI font
- Space Grotesk (500, 600, 700 weights) - Display/heading font