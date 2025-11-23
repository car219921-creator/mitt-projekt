# Design Guidelines: Gaming Price Comparison Platform

## Design Approach

**Reference-Based Approach** drawing inspiration from:
- **PCPartPicker/Newegg**: Clean product comparison layouts with clear pricing hierarchy
- **CamelCamelCamel/Keepa**: Price tracking visualization and deal indicators
- **Razer/Corsair**: Gaming-oriented visual language without excessive flash
- **Slickdeals**: Urgency-driven deal presentation with clear value communication

**Core Principle**: Trust and speed. Users need to quickly identify genuine deals and take action. Every element should communicate value, legitimacy, and urgency.

## Typography System

**Font Stack**:
- Primary: Inter (Google Fonts) - Clean, modern, excellent for numbers/data
- Accent: Space Grotesk (Google Fonts) - For headings and deal callouts

**Hierarchy**:
- Hero Headline: Space Grotesk, 48px (bold, 700)
- Section Headers: Space Grotesk, 32px (bold, 700)
- Product Names: Inter, 18px (semibold, 600)
- Prices: Inter, 24px (bold, 700) - current price
- Original Prices: Inter, 16px (regular, 400, strikethrough)
- Discount Badges: Inter, 14px (bold, 700, uppercase)
- Body Text: Inter, 16px (regular, 400)
- Small Text/Meta: Inter, 14px (regular, 400)

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 6, 8, 12, 16 (p-2, h-8, gap-6, etc.)

**Container Structure**:
- Max width: max-w-7xl for main content
- Section padding: py-16 (desktop), py-12 (mobile)
- Component spacing: gap-8 between major sections, gap-4 within components

**Grid Systems**:
- Product Grid: 4 columns (lg), 2 columns (md), 1 column (mobile)
- Deal Cards: 3 columns (lg), 2 columns (md), 1 column (mobile)
- Comparison Table: Horizontal scroll on mobile, full table on desktop

## Component Library

### Hero Section
- Full-width with gradient overlay
- Centered content with max-w-4xl
- Primary headline + subheadline explaining value proposition
- Search bar (prominent, w-full max-w-2xl)
- Live deal counter ("2,847 deals tracked • Updated 3 min ago")
- NO background image - use gradient treatment instead

### Product Card
- Card with subtle border and hover elevation
- Product image (aspect-ratio-square, object-cover)
- Store logo badge (absolute top-right, small, 32px)
- Product name (2-line truncate)
- Current price (large, prominent)
- Original price (smaller, strikethrough, muted)
- Discount badge (absolute top-left, vibrant accent)
- "View Deal" button (full-width within card)
- Last updated timestamp (small text, bottom)

### Deal Highlight Cards
- Larger than standard product cards
- Include price history sparkline (simple line graph)
- "Hot Deal" or "Black Friday" badge
- Countdown timer for limited deals
- Stock indicator (In Stock/Low Stock/Out of Stock)

### Price Comparison Table
- Fixed header on scroll
- Store logos in first column
- Current price (bold)
- Price difference from lowest (in parentheses, muted)
- "Go to Store" CTA buttons
- Alternating row backgrounds for readability
- "Lowest Price" highlight treatment

### Filter Sidebar
- Sticky position on scroll
- Category checkboxes with product counts
- Price range slider
- Store filter toggles
- Discount percentage slider (20%+, 30%+, 50%+)
- "Clear All" option

### Navigation
- Top nav with logo left, categories center, search icon right
- Black Friday banner (sticky, dismissible, high contrast)
- Breadcrumbs below header for category navigation

### Footer
- Three columns: About/Categories/Contact
- Newsletter signup (simple email input + button)
- Social links with icons
- Affiliate disclosure (small text)

## Images

### Product Images
- **Location**: Product cards, comparison tables, deal highlights
- **Description**: High-quality product photography on clean white/transparent backgrounds
- **Treatment**: Aspect ratio 1:1, object-contain for full product visibility
- **Fallback**: Placeholder with product category icon if image unavailable

### Store Logos
- **Location**: Product cards (top-right badge), comparison table (first column)
- **Description**: Official store logos (Webhallen, Inet, Elgiganten, Amazon)
- **Treatment**: Small (32-48px), grayscale with color on hover for consistency

**No Hero Image**: Hero uses gradient background with prominent search functionality instead

## Key UX Patterns

### Deal Communication
- Discount percentage in contrasting badge (e.g., "-45%")
- Savings amount in kronor below ("Save 899 kr")
- Price drop indicator (green arrow + percentage)
- "Lowest price in 30 days" label for significant deals

### Trust Indicators
- Last updated timestamps on all prices
- Price history graphs (7/30/90 day views)
- Stock status with visual indicators
- Store ratings/reliability scores

### Black Friday Mode
- Site-wide banner announcing active Black Friday tracking
- Special "BF" badges on qualifying deals
- Dedicated "/blackfriday" route with countdown timer
- Sorted by highest discounts first

### Data Density
- Use of badges, icons, and color coding to reduce text
- Compact layouts that show 12-16 products above fold
- Quick-scan price comparison without clicks
- Filters that don't require opening modals

## Visual Hierarchy

**Priority Order**:
1. Discount percentage/savings (largest, most vibrant)
2. Current price (large, bold)
3. Product name and image (medium prominence)
4. Store logo and CTA (supporting elements)
5. Meta information (small, muted)

## Accessibility

- High contrast ratios for all price information
- Clear focus states on interactive elements
- Keyboard navigation for filters and product grids
- Screen reader labels for price comparisons
- ARIA labels for deal badges and stock indicators

## Responsive Behavior

- Mobile: Single column, collapsible filters, sticky "Filter" button
- Tablet: 2-column grid, sidebar filters
- Desktop: 3-4 column grid, persistent sidebar filters
- Price comparison tables: Horizontal scroll on mobile, card-based view alternative

This design prioritizes rapid deal identification, trust through transparency, and immediate action-taking—essential for a price comparison platform in the competitive gaming market.