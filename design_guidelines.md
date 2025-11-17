# Sparta Cricket Coaching - Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from sports coaching platforms and service booking experiences (Airbnb's booking flow, ClassPass's service cards, fitness coaching sites). Cricket-themed aesthetic with energetic, professional feel that inspires action and builds trust.

## Core Design Elements

### Typography
- **Primary Font**: Poppins (Google Fonts) - Bold, modern, sporty feel
- **Secondary Font**: Inter (Google Fonts) - Clean readability for body content
- **Hierarchy**:
  - Hero Headline: 3xl-5xl, extrabold
  - Section Headers: 2xl-3xl, bold
  - Service Titles: xl-2xl, semibold
  - Body Text: base-lg, regular
  - Pricing: 2xl-4xl, bold (emphasize value)

### Layout System
**Spacing Units**: Tailwind 4, 8, 12, 16 units for consistency
- Section padding: py-16 to py-24 (desktop), py-12 (mobile)
- Component spacing: gap-8 between major elements, gap-4 within components
- Container: max-w-7xl with px-4

### Component Library

**Hero Section**
- Full-width hero with cricket action background image (batsman mid-swing or bowler in action)
- Overlaid content: Business name, tagline "Elevate Your Cricket Game", primary CTA ("Book Free Intro Session")
- Height: 85vh with centered content
- Buttons with backdrop blur on image background

**Services Grid**
- 2x2 grid (lg:grid-cols-2) for four services: One-on-One, Group, Intro, Online Classes
- Each card: Icon/cricket graphic, service name, price prominently displayed, brief description, "Select" button
- Hover elevation effect on cards
- Calendly card includes embedded scheduling widget

**Pricing Calculator Section**
- Interactive calculator showing bulk discounts
- Toggle or input for hours (5 hours = 10% off, 10 hours = 20% off)
- Real-time price calculation display
- Comparison table showing regular vs. discounted pricing
- "Add to Cart" button from calculator

**Shopping Cart Interface**
- Sticky cart icon in header with item count badge
- Slide-out cart panel showing selected sessions, quantities, applied discounts
- Line items with remove option
- Total breakdown: Subtotal, Discount Applied, Final Total
- "Proceed to Payment" CTA

**Booking Calendar**
- Clean monthly calendar view with available slots highlighted
- Session type selector above calendar
- Time slot picker for selected date
- Confirmation summary before adding to cart

**Payment Section**
- UPI prominently featured with QR code (generated from UPI ID)
- Payment instructions: "Scan & Pay" with UPI ID displayed
- Upload payment screenshot option
- Confirmation message

**About/Coach Profile**
- Single column with coach headshot, credentials, coaching philosophy
- Cricket achievements or certifications displayed as badges
- Video introduction option

**Testimonials**
- 3-column grid (lg:grid-cols-3, md:grid-cols-2)
- Student photos, quote, name, age/achievement
- Star ratings

**FAQ Accordion**
- Single column, expandable sections
- Categories: Sessions, Payment, Equipment, Cancellation Policy

**Contact Footer**
- 3-column layout: Contact info (phone, Instagram), Quick links, Newsletter signup
- Social media icons with links
- Business hours, location if applicable

### Images
**Required Images**:
1. **Hero Background**: Dynamic cricket action shot (batsman hitting six or fast bowler in delivery stride) - full-width, 85vh
2. **About Section**: Professional headshot of coach with cricket equipment
3. **Service Cards**: Small cricket icon graphics (bat, ball, stumps, laptop for online)
4. **Testimonial Section**: Student/client photos
5. **UPI QR Code**: Auto-generated from UPI ID

### Animations
- Minimal, purposeful only
- Smooth scroll to sections
- Card hover lifts (translate-y slight)
- Cart slide-in animation
- No distracting scroll effects

### Mobile Optimization
- Hero: 70vh on mobile, stacked content
- Services: Single column stack on mobile
- Cart: Full-screen overlay on mobile
- Calendar: Simplified mobile-friendly date picker
- All grids collapse to single column below md breakpoint

### Critical Interactions
- Clear "Book Now" CTAs throughout
- Easy service selection → cart → payment flow
- Visible cart status at all times
- One-click access to Calendly for online classes
- Direct Instagram/phone contact buttons in fixed positions