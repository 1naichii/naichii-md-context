# Website Implementation Rules
## Detailed Technical Specifications for AI Web Development

> **Version**: 1.0
> **Based on**: 23 UX Laws from UXtweak
> **Purpose**: Concrete implementation rules for building user-friendly websites

---

# TABLE OF CONTENTS

1. [Layout & Grid System](#1-layout--grid-system)
2. [Typography Rules](#2-typography-rules)
3. [Color System](#3-color-system)
4. [Spacing & White Space](#4-spacing--white-space)
5. [Navigation Design](#5-navigation-design)
6. [Buttons & CTAs](#6-buttons--ctas)
7. [Forms & Input Fields](#7-forms--input-fields)
8. [Cards & Content Display](#8-cards--content-display)
9. [Loading States & Feedback](#9-loading-states--feedback)
10. [Responsive Design](#10-responsive-design)
11. [Accessibility Requirements](#11-accessibility-requirements)
12. [Performance Rules](#12-performance-rules)
13. [E-commerce Specific](#13-e-commerce-specific)
14. [Dashboard & Data Display](#14-dashboard--data-display)
15. [Animation & Micro-interactions](#15-animation--micro-interactions)
16. [Modal & Dialog Rules](#16-modal--dialog-rules)
17. [Search Implementation](#17-search-implementation)
18. [Error Handling & Messages](#18-error-handling--messages)
19. [Image & Media Rules](#19-image--media-rules)
20. [Copy & Content Writing](#20-copy--content-writing)

---

## 1. LAYOUT & GRID SYSTEM

### 1.1 Grid Structure

**Desktop Grid (992px+):**
```
Maximum width: 1200px (centered)
Columns: 12-column grid
Gutter: 24px between columns
Margins: 24px on each side
```

**Tablet Grid (768px - 991px):**
```
Maximum width: 100%
Columns: 8-column grid
Gutter: 16px between columns
Margins: 16px on each side
```

**Mobile Grid (< 768px):**
```
Maximum width: 100%
Columns: 4-column grid
Gutter: 12px between columns
Margins: 12px on each side
```

### 1.2 Container Rules

```css
/* Always use containers for content */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

/* Fluid container for full-width sections */
.container-fluid {
  width: 100%;
  padding: 0 24px;
}
```

### 1.3 Section Layout

**Section Spacing:**
```
Top padding: 64px (desktop), 48px (tablet), 32px (mobile)
Bottom padding: 64px (desktop), 48px (tablet), 32px (mobile)
Alternate sections: Use different background colors to separate
```

**Section Maximums:**
```
Text content: 800px max width (readability limit)
Hero section: Full width or centered container
Card grids: Follow grid system
```

### 1.4 Layout Patterns

**Two-Column Layout:**
```
Desktop: 66% / 33% split
Tablet: Stack vertically
Mobile: Stack vertically
Gap: 24px (desktop), 16px (tablet/mobile)
```

**Three-Column Layout:**
```
Desktop: Equal thirds or 50% / 25% / 25%
Tablet: Stack or 2 rows
Mobile: Stack vertically
```

---

## 2. TYPOGRAPHY RULES

### 2.1 Font Size Scale

Use modular scale (1.25 or major third):

```
H1: 48px (mobile: 36px)
H2: 36px (mobile: 28px)
H3: 28px (mobile: 24px)
H4: 24px (mobile: 20px)
H5: 20px (mobile: 18px)
H6: 18px (mobile: 16px)

Body Large: 18px
Body Base: 16px
Body Small: 14px
Caption: 12px
```

### 2.2 Font Weights

```
Headings: 600-700 (semi-bold to bold)
Body text: 400-500 (normal to medium)
Labels: 500-600 (medium to semi-bold)
Links: Same as body with underline on hover
```

### 2.3 Line Height

```
Headings: 1.2 - 1.3
Body text: 1.5 - 1.6
Captions/Small text: 1.4
```

### 2.4 Font Families

**Heading Font:** One modern sans-serif (e.g., Inter, Poppins, system-ui)
**Body Font:** Same as heading for consistency
**Monospace:** For code, numbers (e.g., 'SF Mono', 'Fira Code')

### 2.5 Text Color Hierarchy

```
Primary text: #1a1a1a (nearly black)
Secondary text: #666666 (medium gray)
Disabled text: #999999 (light gray)
Link text: Brand color or #0066cc
Visited link: #551a8b or darker variant
```

### 2.6 Text Length Rules

**Optimal Reading:**
```
Line length: 60-75 characters (including spaces)
Max width for paragraphs: 800px
Min width: 320px (don't make lines too short)
```

**Paragraph Spacing:**
```
Margin bottom: 16px (desktop), 12px (mobile)
Between sections: 24px+
```

---

## 3. COLOR SYSTEM

### 3.1 Color Palette Structure

Define these color categories:

```
PRIMARY - Main brand color
- Base: Main brand color
- Light: 10% lighter
- Lighter: 20% lighter
- Dark: 10% darker
- Darker: 20% darker

SECONDARY - Accent color
- Same variants as primary

NEUTRAL - Grays
- 50: Lightest (backgrounds)
- 100: Very light
- 200: Light
- 300: Medium-light
- 400: Medium
- 500: Medium (base gray)
- 600: Medium-dark
- 700: Dark
- 800: Very dark
- 900: Darkest (text)

SEMANTIC
- Success: Green (#10b981)
- Warning: Yellow/Orange (#f59e0b)
- Error: Red (#ef4444)
- Info: Blue (#3b82f6)
```

### 3.2 Color Usage Rules

**Background Colors:**
```
Page background: White or neutral-50
Section background: White or neutral-100 (alternating)
Card background: White
Input background: White
Disabled background: neutral-100
```

**Text Colors:**
```
Primary text: neutral-900
Secondary text: neutral-600
Tertiary text: neutral-400
Link text: Primary or primary-600
Link hover: Primary-700
```

**Border Colors:**
```
Default border: neutral-200
Focus border: Primary
Error border: Error
Success border: Success
```

### 3.3 Contrast Requirements

**WCAG AA Standards:**
```
Normal text: Minimum 4.5:1 contrast ratio
Large text (18px+): Minimum 3:1 contrast ratio
UI components: Minimum 3:1 contrast ratio against background
```

### 3.4 Color Psychology

```
Primary CTAs: Primary brand color
Secondary CTAs: Neutral with primary border
Destructive actions: Red (#ef4444)
Success confirmation: Green (#10b981)
Information: Blue (#3b82f6)
```

---

## 4. SPACING & WHITE SPACE

### 4.1 Spacing Scale

Use 4px base scale (consistent throughout):

```
0: 0
1: 4px
2: 8px
3: 12px
4: 16px
5: 20px
6: 24px
8: 32px
10: 40px
12: 48px
16: 64px
20: 80px
24: 96px
```

### 4.2 Component Spacing

**Buttons:**
```
Horizontal padding: 16-24px
Vertical padding: 12-16px
Gap between buttons: 12px
Gap between button groups: 24px
```

**Form Fields:**
```
Label to input: 8px
Between fields: 16px
Between sections: 24px
Helper text to field: 4px
```

**Cards:**
```
Card padding: 24px (desktop), 16px (mobile)
Gap between cards: 24px (desktop), 16px (mobile)
Card gap to container: 24px
```

**Navigation:**
```
Nav item padding: 12px 16px
Gap between items: 8px
Gap between groups: 24px
Logo to nav items: 32px
```

### 4.3 White Space Rules

**Minimum White Space:**
```
Between unrelated elements: 32px+
Around important content: 48px+
Between sections: 64px+
```

**Breathing Room:**
```
Text should never touch edges (minimum 16px)
Images need margin around them
Cards need visible gap
Buttons need space from other elements
```

---

## 5. NAVIGATION DESIGN

### 5.1 Top Navigation (Header)

**Desktop Header (992px+):**
```
Height: 64-72px
Logo: Left, 32-40px height
Navigation: Center or left-aligned
Actions (cart, account): Right, 48px apart
Sticky header: Add shadow on scroll
```

**Mobile Header (< 992px):**
```
Height: 56-60px
Logo: Left or center
Menu button: Right
Search icon: Right (if needed)
Actions: Move to menu or bottom
```

### 5.2 Navigation Items

**Nav Link Styles:**
```
Padding: 12px 16px
Font: 16px, weight 500
Hover: Background color change or underline
Active: Bold, underline, or pill background
Dropdown indicator: Down chevron icon
```

**Nav Menu Limits:**
```
Top level items: Maximum 7
Dropdown items: Maximum 10 (consider mega menu for more)
Use "More" dropdown for extra items
```

### 5.3 Hamburger Menu (Mobile)

**Full-Screen Drawer:**
```
Width: 100% or 80% max-width: 320px
Animation: Slide from right
Overlay: Semi-transparent black
Close button: Top-right, clearly visible
```

**Menu Item Styles:**
```
Padding: 16px 24px
Font: 18px
Divider between sections: 1px border
Submenu: Indented or accordion style
```

### 5.4 Breadcrumbs

**Breadcrumb Rules:**
```
Location: Below header, above content
Separator: "/" or ">"
Font: 14px
Color: Secondary text
Last item: Darker, not clickable
Click area: Entire item + padding
```

### 5.5 Footer Navigation

**Footer Structure:**
```
Top section: Links in columns (4 max)
Middle section: Newsletter, social
Bottom section: Copyright, legal

Column heading: 16px, weight 600
Link spacing: 12px vertical
Section padding: 48px minimum
```

---

## 6. BUTTONS & CTAS

### 6.1 Button Sizes

```
EXTRA-LARGE:
Height: 56px
Padding: 16px 32px
Font: 18px
Border radius: 8px

LARGE (default for primary CTAs):
Height: 48px
Padding: 14px 28px
Font: 16px
Border radius: 6px

MEDIUM:
Height: 40px
Padding: 10px 20px
Font: 14-15px
Border radius: 4-6px

SMALL:
Height: 32px
Padding: 6px 16px
Font: 13-14px
Border radius: 4px

EXTRA-SMALL:
Height: 28px
Padding: 4px 12px
Font: 12px
Border radius: 4px
```

### 6.2 Button Types & Hierarchy

**Primary Button:**
```
Background: Primary brand color
Text: White
Hover: Darken by 10%
Active: Darken by 20%
Shadow: Subtle (optional)
Use: Main action, one per screen
```

**Secondary Button:**
```
Background: White or transparent
Border: 2px solid primary color
Text: Primary color
Hover: Primary background with white text
Use: Alternative action
```

**Tertiary/Ghost Button:**
```
Background: Transparent
Text: Primary or secondary color
Hover: Light background (neutral-100)
Use: Low-emphasis actions
```

**Destructive Button:**
```
Background: Error color
Text: White
Hover: Darker error
Use: Delete, remove, cancel
```

### 6.3 Button States

```
DEFAULT: Base styles
HOOVER: Darken background, lift slightly
ACTIVE: Press down effect
FOCUS: Visible ring/outline (accessibility)
DISABLED: 50% opacity, no pointer events, gray
LOADING: Spinner, disabled state
```

### 6.4 Button Placement

**CTA Placement Rules:**
```
Primary CTA: Above fold, prominently displayed
Secondary CTA: Below primary or in footer
Form submit: Right-aligned or full width (mobile)
Card actions: Bottom-right of card
Sticky CTA: Bottom of screen on mobile
```

**Button Groups:**
```
Horizontal: 12px gap
Primary on right (for forward actions)
Primary on left (for backward actions)
Destructive: Separate from other actions
```

### 6.5 Icon Buttons

**Icon Button Sizing:**
```
Container: 40×40px minimum (44×44px for touch)
Icon: 20-24px
Padding: Balanced to center icon
Border radius: 4-8px (circular is common)
```

**Icon Button with Text:**
```
Icon on left or right of text
Gap: 8px between icon and text
Same height as text-only buttons
```

---

## 7. FORMS & INPUT FIELDS

### 7.1 Form Layout

**Form Container:**
```
Max width: 600px (centered)
Padding: 32px (desktop), 24px (mobile)
Background: White or card
Border radius: 8-12px
```

**Field Spacing:**
```
Label to input: 4-8px
Between fields: 16-20px
Between sections: 32px
Submit button top margin: 24px
```

### 7.2 Input Field Sizing

**Text Input:**
```
Height: 44-48px (touch-friendly)
Padding: 12px 16px
Border: 1px solid neutral-300
Border radius: 6px
Font: 16px (prevents zoom on mobile)
```

**Textarea:**
```
Min height: 120px
Padding: 12px 16px
Resize: Vertical only
```

**Select Dropdown:**
```
Height: 44-48px
Same styles as text input
Custom arrow indicator on right
```

### 7.3 Label Rules

**Label Styles:**
```
Font: 14px, weight 500-600
Color: Primary text
Position: Above input (standard)
Required indicator: Red asterisk
```

**Required vs Optional:**
```
Mark required fields with asterisk
OR mark optional fields with "(optional)"
Don't mark both - pick one approach
Be consistent throughout form
```

### 7.4 Placeholder Text

**Placeholder Rules:**
```
Use example format, not label repetition
Good: "you@example.com"
Bad: "Enter your email"
Don't use placeholder as label
Disappears on focus (standard behavior)
```

### 7.5 Helper Text & Validation

**Helper Text:**
```
Font: 12-13px
Color: Secondary text
Position: Below input
Gap from input: 4px
Content: Format hints, examples
```

**Error Messages:**
```
Font: 13-14px
Color: Error color
Position: Below input or inline
Icon: Error icon on left
Style: Bold or weight 500
```

**Success Messages:**
```
Font: 13-14px
Color: Success color
Icon: Checkmark
Position: Below input or inline
```

### 7.6 Validation Timing

```
ON BLUR: Validate field when user leaves
ON TYPE: Validate after 500ms delay (debounced)
ON SUBMIT: Validate all fields
REAL-TIME: Only for clear yes/no (email format, username taken)
```

### 7.7 Multi-Step Forms

**Progress Indicator:**
```
Type: Steps or progress bar
Position: Top of form
Style: Numbered circles or pills
Current step: Highlighted
Completed steps: Checkmark or filled
```

**Step Navigation:**
```
"Back" button: Left-aligned
"Next/Continue" button: Right-aligned
"Submit" on final step: Right-aligned
Disable "Next" until valid (optional)
```

### 7.8 Form Best Practices

**Single Column Layout:**
```
Always: Single column for main form
Sometimes: 2 columns for related fields (city/state)
Never: 3+ columns (confusing)
```

**Smart Defaults:**
```
Pre-select most common option
Remember user preferences
Auto-fill from known data
Suggest based on context
```

**Input Masks:**
```
Phone numbers: Auto-format as user types
Dates: Use date picker
Credit cards: Group in 4s
SSN/Tax ID: Auto-add dashes
```

---

## 8. CARDS & CONTENT DISPLAY

### 8.1 Card Structure

**Card Container:**
```
Padding: 24px (desktop), 16px (mobile)
Border radius: 12px
Border: 1px solid neutral-200
Background: White
Shadow: Subtle on hover (optional)
```

**Card Sections:**
```
Media/image: Top, full width
Content: Below media
Actions: Bottom of card
Spacing: 16px between sections
```

### 8.2 Card Types

**Product Card:**
```
Image: Aspect ratio 1:1 or 4:3
Title: 16-18px, weight 600, max 2 lines
Price: 18-20px, bold, accent color
Description: 14px, max 2-3 lines
CTA: "Add to Cart" at bottom
```

**Article Card:**
```
Image: Aspect ratio 16:9
Category: Label above title (12px)
Title: 20px, max 2 lines
Excerpt: 14-15px, max 3 lines
Meta: Date, read time (12px)
```

**Profile Card:**
```
Avatar: Circular, 80-100px
Name: 18-20px, bold
Title/Role: 14-15px
Bio: 14px, max 3 lines
Actions: Follow, message buttons
```

### 8.3 Card Grids

**Grid Layouts:**
```
2 columns: 50% each, 24px gap
3 columns: 33% each, 24px gap
4 columns: 25% each, 24px gap
Responsive: Stack on mobile
```

**Card Alignment:**
```
Same height cards: Use flex or grid
Content top-align: Natural
Actions bottom-align: margin-top: auto
```

### 8.4 Empty States

**Empty State Design:**
```
Icon/Illustration: Centered, large
Message: Clear, helpful explanation
Action: Primary button to resolve
Style: Centered, padded container
```

---

## 9. LOADING STATES & FEEDBACK

### 9.1 Loading Indicators

**Spinner Styles:**
```
Size: 24-32px
Color: Primary or neutral
Position: Center of loading area
Background: Optional semi-transparent overlay
```

**Skeleton Screens:**
```
Color: Neutral-200 or gradient shimmer
Animation: Subtle pulse or shimmer
Shape: Match actual content layout
Duration: Until content loads
```

**Progress Bars:**
```
Height: 4-8px
Color: Primary brand color
Background: Neutral-200
Border radius: Full (pill)
Animation: Smooth transition
Percentage: Show numeric value
```

### 9.2 Button Loading States

**Loading Button:**
```
Text: Change to "Loading..." or hide
Spinner: Small, left of text or replacing text
State: Disabled during loading
Duration: Minimum 500ms (feels intentional)
```

### 9.3 Feedback Timing

```
Instant feedback: < 100ms (hover, focus)
Short wait: < 1s (button state change)
Medium wait: 1-3s (spinner)
Long wait: > 3s (progress bar + time estimate)
```

### 9.4 Success Feedback

**Success Indicators:**
```
Checkmark icon: Green, animated
Toast message: Bottom or top-right
Auto-dismiss: After 3-5 seconds
Action button: Optional ("Undo")
```

### 9.5 Error Feedback

**Error Display:**
```
Inline: Below field with error
Toast: For general errors
Modal: For critical errors
Style: Red background or border
Icon: Error or warning icon
```

---

## 10. RESPONSIVE DESIGN

### 10.1 Breakpoints

```
XS: < 576px (small phones)
SM: 576px - 767px (large phones)
MD: 768px - 991px (tablets)
LG: 992px - 1199px (small laptops)
XL: 1200px - 1399px (desktops)
XXL: 1400px+ (large screens)
```

### 10.2 Mobile-First Approach

**Start with mobile styles:**
```
Default: Mobile styles (< 768px)
MD breakpoint: Tablet styles
LG breakpoint: Desktop styles
Use min-width queries
```

### 10.3 Responsive Typography

**Fluid Typography:**
```
Use clamp() for fluid sizing
H1: clamp(36px, 5vw, 48px)
Body: clamp(16px, 2vw, 18px)
Or use fixed sizes per breakpoint
```

### 10.4 Responsive Layouts

**Grid Behavior:**
```
Mobile: 1 column (100%)
Tablet: 2 columns (50%)
Desktop: 3-4 columns
Use auto-fit/auto-fill for flexibility
```

**Navigation Behavior:**
```
Desktop: Horizontal menu
Tablet: May collapse or simplify
Mobile: Hamburger menu
Always test at 375px width
```

### 10.5 Touch Targets

**Minimum Touch Sizes:**
```
Buttons: 44×44px minimum
Links: Include padding for 44px height
Icons: In 44×44px container
Gaps: 8px minimum between targets
```

---

## 11. ACCESSIBILITY REQUIREMENTS

### 11.1 Semantic HTML

**Always Use:**
```
<nav> for navigation
<main> for main content
<header> for page header
<footer> for footer
<article> for self-contained content
<section> for thematic groups
<button> for actions (not div)
<label> for form inputs
```

### 11.2 ARIA Attributes

**Required ARIA:**
```
aria-label: For icons without text
aria-describedby: For additional info
aria-expanded: For toggle states
aria-current: For current page/item
aria-live: For dynamic content
role: When semantic HTML not enough
```

### 11.3 Keyboard Navigation

**Tab Order:**
```
Logical left-to-right, top-to-bottom
Visible focus indicators on all interactive elements
Skip to main content link
Trap focus in modals
Escape closes modals/dropdowns
```

**Keyboard Shortcuts:**
```
Tab/Shift+Tab: Navigate
Enter/Space: Activate buttons/arrows
Escape: Close modals/menus
Arrow keys: Navigate within widgets
```

### 11.4 Screen Reader Support

**Image Alt Text:**
```
Descriptive for meaningful images
Empty alt="" for decorative images
Include text content in alt if needed
```

**Form Labels:**
```
Every input has a label
Labels describe the input (not just "input")
Error messages associated with inputs
```

### 11.5 Color Accessibility

**Contrast Ratios:**
```
Normal text: 4.5:1 minimum
Large text (18px+): 3:1 minimum
UI components: 3:1 minimum
Don't rely on color alone (use icons/labels)
```

---

## 12. PERFORMANCE RULES

### 12.1 Loading Performance

**Target Metrics:**
```
First Contentful Paint: < 1.5s
Largest Contentful Paint: < 2.5s
Time to Interactive: < 3.5s
Cumulative Layout Shift: < 0.1
First Input Delay: < 100ms
```

### 12.2 Image Optimization

**Image Rules:**
```
Use WebP format with JPEG fallback
Compress all images (80% quality or less)
Use responsive images (srcset)
Lazy load images below fold
Use appropriate dimensions (don't scale down)
Consider AVIF for modern browsers
```

### 12.3 Code Optimization

**CSS/JS:**
```
Minify CSS and JavaScript
Remove unused CSS
Defer non-critical JS
Code splitting for large apps
Tree shaking to remove dead code
```

### 12.4 Font Loading

**Font Performance:**
```
Use font-display: swap
Preload critical fonts
Subset fonts to used characters
Consider system fonts for performance
```

### 12.5 Caching Strategy

**Cache Rules:**
```
Static assets: 1 year cache
HTML: Short cache or no-cache
API responses: Appropriate cache headers
Service worker for offline capability
```

---

## 13. E-COMMERCE SPECIFIC

### 13.1 Product Listing Page

**Product Card:**
```
Image: High quality, multiple angles on hover
Badges: Sale, New, Bestseller (top corner)
Title: Clear, descriptive
Price: Current (bold), Original (strikethrough)
Rating: Stars + count
Quick view: Hover or button
```

**Filters & Sorting:**
```
Filters: Left sidebar or drawer
Sort: Dropdown at top
Results count: "Showing X of Y products"
Active filters: Clearable chips/pills
```

### 13.2 Product Detail Page

**Layout:**
```
Gallery: Left or top (large images)
Info: Right or below images
Sticky add to cart: On mobile
Reviews: Below product info
Related products: Bottom
```

**Image Gallery:**
```
Main image: Large, clear
Thumbnails: Below or to side
Zoom: On click or hover
Multiple images: 4-8 minimum
Video: If available
```

**Purchase Options:**
```
Price: Prominent, clear
Variants: Color, size selectable
Quantity: Incrementer (+/-)
Stock status: "In stock" or "X left"
CTA: "Add to Cart" (primary, large)
```

### 13.3 Shopping Cart

**Cart Item:**
```
Image: Small thumbnail
Title: Linked to product
Variant: Selected options shown
Price: Per item
Quantity: Adjustable input
Remove: Clear button
Subtotal: Per item (price × qty)
```

**Cart Summary:**
```
Subtotal: Items total
Shipping: Estimate or "Calculated at checkout"
Tax: If shown
Total: Prominent, bold
Checkout CTA: Large, primary button
```

### 13.4 Checkout Flow

**Multi-Step Checkout:**
```
Step 1: Shipping info
Step 2: Shipping method
Step 3: Payment info
Step 4: Review (optional)
Progress indicator throughout
```

**Payment Options:**
```
Credit card form: Secure, validated
Digital wallets: Apple Pay, Google Pay
PayPal: If available
Guest checkout: Always an option
```

---

## 14. DASHBOARD & DATA DISPLAY

### 14.1 Dashboard Layout

**Grid Structure:**
```
Header: Page title, actions
Sidebar: Navigation (optional)
Main: KPI cards + charts
KPI cards: Top row, 3-4 across
Charts: 2-3 columns below
Tables: Full width below charts
```

### 14.2 KPI Cards

**KPI Card Design:**
```
Value: Large, prominent (32-48px)
Label: Smaller above value (14-16px)
Change: Percentage with arrow (green/red)
Trend: Mini sparkline (optional)
Icon: Optional, subtle
```

### 14.3 Charts & Graphs

**Chart Rules:**
```
Clear title and labels
Legend for multiple series
Tooltips on hover
Accessible: Text description
Responsive: Stack on mobile
Color: Use semantic colors
```

### 14.4 Data Tables

**Table Styles:**
```
Headers: Bold, centered or left-aligned
Row height: 48px minimum
Stripes: Every other row (neutral-50)
Hover: Highlight row on hover
Border: Bottom border between rows
```

**Table Responsive:**
```
Desktop: Full table
Tablet: May hide less important columns
Mobile: Card view or horizontal scroll
```

### 14.5 Status Indicators

**Status Badges:**
```
Success: Green background, dark text
Warning: Yellow background, dark text
Error: Red background, white text
Info: Blue background, white text
Neutral: Gray background
Pill shape or rounded rectangle
```

---

## 15. ANIMATION & MICRO-INTERACTIONS

### 15.1 Animation Principles

**Timing:**
```
Fast: 100-200ms (hover, focus)
Medium: 200-300ms (modals, dropdowns)
Slow: 300-500ms (page transitions)
Never: Over 500ms (feels sluggish)
```

**Easing:**
```
In: Ease-out (starts fast, slows)
Out: Ease-in (starts slow, speeds up)
In-out: Ease-in-out (both)
Default: ease or ease-out
```

### 15.2 Hover Animations

**Button Hover:**
```
Lift: Translate Y -2px
Shadow: Increase slightly
Background: Darken by 10%
Duration: 150-200ms
```

**Card Hover:**
```
Shadow: Increase depth
Lift: Optional Y translation
Image: Scale up slightly (1.05x)
Duration: 200-300ms
```

### 15.3 Page Transitions

**Transition Types:**
```
Fade: 200-300ms
Slide: 300ms
Expand/collapse: 250ms
Stagger: For list items (50ms delay each)
```

### 15.4 Loading Animations

**Spinner Animation:**
```
Type: Rotating circle
Duration: 1s (infinite)
Easing: Linear
Size: 24-48px
```

**Skeleton Shimmer:**
```
Direction: Left to right
Duration: 1.5s (infinite)
Easing: Ease-in-out
Gradient: Light to slightly darker
```

---

## 16. MODAL & DIALOG RULES

### 16.1 Modal Structure

**Modal Container:**
```
Max width: 600px (standard), 800px (large)
Max height: 90vh
Padding: 32px (desktop), 24px (mobile)
Border radius: 12-16px
Background: White
Shadow: Large, dark
```

**Overlay:**
```
Background: Semi-transparent black (50-60%)
Animation: Fade in with modal
Click to close: Yes
Escape to close: Yes
```

### 16.2 Modal Header

**Header Styles:**
```
Title: 24px, weight 600
Close button: Top-right, 40×40px
Border bottom: Optional (1px)
Padding: 24px (top), 16px (bottom)
```

### 16.3 Modal Footer

**Footer Actions:**
```
Padding: 16px top, 24px bottom
Border top: Optional (1px)
Buttons: Right-aligned
Cancel: Left or secondary
Primary: Right, prominent
```

### 16.4 Modal Behavior

**Animation:**
```
Open: Fade in + scale up or slide down
Close: Fade out + scale down or slide up
Duration: 200-300ms
Easing: Ease-out
```

**Focus Management:**
```
Focus trap: Stay within modal
Initial focus: First input or close button
Return focus: On close, return to trigger
```

---

## 17. SEARCH IMPLEMENTATION

### 17.1 Search Input

**Search Field:**
```
Width: 300-400px (desktop), 100% (mobile)
Height: 44-48px
Icon: Search icon on left
Clear button: X on right (when has value)
Placeholder: "Search..."
```

### 17.2 Search Results

**Results Display:**
```
Count: "X results for 'query'"
Results per page: 12-24
Sorting: Relevance, date, price
Filters: Relevant to content type
No results: Helpful message + suggestions
```

### 17.3 Autocomplete

**Autocomplete Dropdown:**
```
Max height: 300px
Scrollable: Yes
Highlight: Matched text
Categories: Group by type
Keyboard nav: Arrow keys + enter
```

### 17.4 Advanced Search

**Filters:**
```
Collapsible: For many options
Clear all: Button to reset
Active filters: Show as chips
Multi-select: Checkboxes or chips
```

---

## 18. ERROR HANDLING & MESSAGES

### 18.1 Error Message Styles

**Inline Errors:**
```
Position: Below field or right side
Color: Error red (#ef4444)
Icon: Error or warning icon
Font: 13-14px
Style: Bold or weight 500
```

**Toast Errors:**
```
Position: Bottom-center or top-right
Background: White with red border
Icon: Error icon
Action: Dismiss button
Duration: Auto-dismiss after 5s
```

**Modal Errors:**
```
Use for: Critical errors only
Title: Clear error description
Message: Helpful explanation
Action: Primary button to resolve
Icon: Large error illustration
```

### 18.2 Error Message Content

**Good Error Messages:**
```
Specific: What went wrong
Actionable: How to fix it
Human: Plain language
Positive: Focus on solution
```

**Examples:**
```
Bad: "Error 404"
Good: "Page not found. Let's get you home."

Bad: "Invalid email"
Good: "Please enter a valid email address (like you@example.com)"

Bad: "Required field"
Good: "Please enter your name to continue"
```

### 18.3 Empty States

**Empty State Design:**
```
Illustration: Large, centered
Headline: Clear, friendly
Message: Explanation + what to do
Action: Primary CTA button
Style: Centered, padded container
```

---

## 19. IMAGE & MEDIA RULES

### 19.1 Image Sizes

**Common Ratios:**
```
Square: 1:1 (profile, product thumbnails)
Landscape: 16:9 (hero, banners)
Portrait: 4:5 (portraits)
Standard: 4:3 (products, cards)
```

**Responsive Images:**
```
Mobile: 400-600px wide
Tablet: 600-900px wide
Desktop: 900-1200px wide
Retina: 2x for high-DPI screens
```

### 19.2 Image Optimization

**Optimization Rules:**
```
Format: WebP with JPEG/PNG fallback
Quality: 80-85% (good balance)
Compression: Use tools like Squoosh
Responsive: srcset for multiple sizes
Lazy load: Below-fold images
```

### 19.3 Alt Text

**Alt Text Guidelines:**
```
Descriptive: Describe content and context
Concise: 125 characters or less
Keywords: Important keywords natural
Decorative: alt="" if not meaningful
```

### 19.4 Video & Audio

**Media Best Practices:**
```
Autoplay: Never (except muted, background)
Controls: Always visible
Captions: Include for accessibility
Poster: Attractive thumbnail
Responsive: Max-width 100%
```

---

## 20. COPY & CONTENT WRITING

### 20.1 Voice & Tone

**Brand Voice:**
```
Friendly: Approachable, warm
Clear: Simple language
Helpful: Solves problems
Human: Not robotic or corporate
```

### 20.2 Button Copy

**Button Labels:**
```
Action-oriented: Start with verb
Specific: Say what will happen
Concise: 2-3 words max
Examples:
✓ "Sign up free"
✓ "Get started"
✗ "Submit"
✗ "Click here"
```

### 20.3 Headlines

**Headline Rules:**
```
H1: Clear, descriptive, includes main benefit
H2: Scannable, descriptive sections
H3: Specific subsections
Length: H1 under 60 chars, H2 under 80 chars
```

### 20.4 Microcopy

**Help Text:**
```
Placeholders: Examples, not labels
Errors: Helpful, actionable
Success: Celebratory, next step
Instructions: Step-by-step, numbered
```

### 20.5 Content Best Practices

**Writing Guidelines:**
```
Front-load important info
Use active voice
One idea per paragraph
Short sentences (15-20 words)
Subheads to break up text
Bullet points for lists
```

---

# IMPLEMENTATION CHECKLIST

## New Feature/Webpage

### Structure
- [ ] Container with max-width
- [ ] Proper semantic HTML
- [ ] Grid/flex layout
- [ ] Responsive breakpoints

### Typography
- [ ] Proper heading hierarchy
- [ ] Font sizes from scale
- [ ] Line heights set
- [ ] Text colors defined

### Colors
- [ ] Brand colors applied
- [ ] Contrast ratios met
- [ ] Semantic colors for states
- [ ] Consistent usage

### Spacing
- [ ] Consistent margins/padding
- [ ] White space maintained
- [ ] Visual breathing room

### Interactive Elements
- [ ] Buttons sized correctly (44px+)
- [ ] Hover/active/focus states
- [ ] Clear click targets
- [ ] Loading states

### Forms
- [ ] Proper labels
- [ ] Helper text
- [ ] Error messages
- [ ] Validation timing

### Accessibility
- [ ] Semantic HTML
- [ ] ARIA attributes
- [ ] Keyboard navigation
- [ ] Screen reader support

### Performance
- [ ] Images optimized
- [ ] Lazy loading
- [ ] Code minified
- [ ] Proper caching

### Responsive
- [ ] Mobile styles
- [ ] Tablet breakpoint
- [ ] Desktop breakpoint
- [ ] Touch targets

---

**Document Version**: 1.0
**Last Updated**: 2025-12-30
