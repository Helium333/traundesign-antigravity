# UX Studio Website - Ready-to-Use AI Prompts

This document contains copy-paste-ready prompts for building your particle-driven UX design studio website.

---

## 🎯 MASTER PROMPT #1: Particle Engine Foundation
### Use with: Claude.ai (Claude Sonnet 4)

```
You are a Senior Creative Developer specializing in WebGL and Three.js. I need you to create an advanced particle morphing system for a UX design studio website.

CONTEXT:
I'm building a dark-themed portfolio website where particles serve as a visual metaphor for "complexity forming into intuitive design." The particles should be the central design element throughout the entire site.

TECHNICAL REQUIREMENTS:
- Framework: React Three Fiber (R3F) with Next.js 14 App Router
- Particle count: 3,000 particles
- Performance target: 60fps on modern devices
- TypeScript with strict typing
- Must work with both mouse and touch interaction
- Background: Pure black (#000000)

PARTICLE BEHAVIOR:

1. BASE STATE - Multi-layered Wave Pattern:
   - 3 overlapping sine waves with different frequencies
   - Wave 1: amplitude 100px, frequency 0.005, phase 0
   - Wave 2: amplitude 80px, frequency 0.008, phase Math.PI/4
   - Wave 3: amplitude 60px, frequency 0.012, phase Math.PI/2
   - Particles distributed across x-axis (-width/2 to width/2)
   - Y-position follows combined wave function
   - Z-position for depth layering (3 layers: -200, 0, 200)

2. MOUSE INTERACTION:
   - Create 100px radius distortion field around cursor
   - Particles within field get repelled using inverse square law
   - Spring physics for smooth return (tension: 170, friction: 26)
   - Use spatial hashing for efficient collision detection
   - Throttle mouse move events to 60fps max

MORPHING STATES (smooth transitions between 5 formations):

STATE 1: "Idee" (Idea) - Flowing Waves
- The base wave pattern described above
- Slightly animated with subtle breathing effect
- Color: Rainbow gradient with emphasis on cyan and white

STATE 2: "Konzept" (Concept) - Mountain Landscape
- Create mountain peak formation with 3 peaks
- Left peak: height 200px, centered at x=-400
- Center peak: height 300px, centered at x=0
- Right peak: height 180px, centered at x=400
- Ground layer at y=200
- Use triangular wave functions for peak shapes
- Color: White to cyan gradient based on height

STATE 3: "Apps + Web" - Split Formation
- Left half: Mobile phone outline (aspect ratio 9:19)
  - Phone dimensions: 180px wide × 360px tall
  - Rounded corners (radius 20px)
  - Screen area filled with particles in grid pattern
  - Centered at x=-300
- Right half: Flowing wave pattern (similar to STATE 1)
  - Centered at x=300
- Color: Magenta for phone, cyan for waves

STATE 4: "SaaS" - Desktop Monitor
- Monitor outline: 600px wide × 400px tall
- Stand: 60px wide × 100px tall trapezoid
- Base: 120px wide × 20px tall rectangle
- Screen grid: 20×15 particle grid inside monitor
- Centered at x=0, y=0
- Color: White with yellow accents

STATE 5: "Menschzentriert" (Human-Centered) - Human Silhouette
- Head: Circle, radius 60px, centered at (0, -150)
- Torso: Rectangle, 120px wide × 200px tall, centered at (0, 50)
- Left arm: Line from (-60, 0) to (-120, 150)
- Right arm: Line from (60, 0) to (120, 150)
- Left leg: Line from (-30, 150) to (-60, 350)
- Right leg: Line from (30, 150) to (60, 350)
- Use particle density for filled shapes
- Color: Full rainbow gradient based on y-position

PARTICLE VISUAL PROPERTIES:
- Size: 3px diameter circles
- Colors: Use HSL color space for smooth transitions
  - Hue: Map to position or state
  - Saturation: 100%
  - Lightness: 60%
- Opacity: 0.6 base, varies 0.4-0.8 based on z-depth
- Rendering: Use InstancedMesh with custom shader
- Blending: Additive blending for glow effect

ANIMATION SPECIFICATIONS:
- Morphing duration: 2.5 seconds
- Easing: Custom spring physics (not CSS easing)
- Each particle independently interpolates to target position
- Add subtle perlin noise offset (amplitude 5px) during movement
- Idle breathing animation: ±10px oscillation, 4-second period

PERFORMANCE OPTIMIZATIONS:
1. Use InstancedMesh instead of individual meshes
2. Update positions in vertex shader when possible
3. Implement spatial hashing for mouse interaction (grid cell size: 100px)
4. Use requestAnimationFrame with frame time delta
5. Limit calculations to visible particles only (frustum culling)
6. Reuse Vector3 objects (object pooling)
7. Debounce/throttle expensive operations

CODE STRUCTURE:

Please create the following files:

1. `ParticleMorphEngine.tsx` - Main component
   - Manages particle state and rendering
   - Handles morphing transitions
   - Implements mouse interaction
   - Exports props interface

2. `useParticleState.ts` - Custom hook
   - Manages current shape state
   - Provides transition functions
   - Exposes state API to parent components

3. `shapeCalculators.ts` - Pure functions
   - `calculateWavePosition(index, total, time)`
   - `calculateLandscapePosition(index, total)`
   - `calculateMobilePosition(index, total)`
   - `calculateDesktopPosition(index, total)`
   - `calculateHumanPosition(index, total)`
   - Each returns {x, y, z, color}

4. `ParticleShader.glsl` - GLSL shader files
   - Vertex shader for particle positioning
   - Fragment shader for colors and effects

5. `README.md` - Documentation
   - Usage examples
   - Props documentation
   - Performance notes
   - Troubleshooting guide

EXAMPLE USAGE:
```tsx
<ParticleMorphEngine
  particleCount={3000}
  currentShape="wave" // or "landscape" | "mobile" | "desktop" | "human"
  onShapeTransitionComplete={() => console.log("Done")}
  enableMouseInteraction={true}
  performanceMode="high" // or "medium" | "low"
/>
```

ADDITIONAL REQUIREMENTS:
- Add FPS counter in dev mode
- Implement device capability detection
- Graceful degradation for low-end devices
- Proper cleanup on component unmount
- TypeScript types for all props and functions
- Comprehensive error handling
- Performance monitoring hooks

Please provide complete, production-ready code with:
- Detailed inline comments
- Type definitions
- Performance notes
- Example integration
- Troubleshooting tips
```

---

## 🎨 MASTER PROMPT #2: UI Components
### Use with: v0.dev

```
Create a modern, premium dark-themed UI component library for a UX design studio website. The design should feel like Apple meets Awwwards - minimal, bold, and sophisticated.

DESIGN SYSTEM:

Colors:
- Background: #000000 (pure black)
- Surface: #0a0a0a (very dark gray for cards)
- Border: rgba(255, 255, 255, 0.1)
- Text Primary: #ffffff
- Text Secondary: rgba(255, 255, 255, 0.7)
- Text Tertiary: rgba(255, 255, 255, 0.5)
- Accent Rainbow: Linear gradient (cyan → magenta → yellow → white)

Typography:
- Font: Inter (load from Google Fonts)
- Headlines: 600-800 weight, 48-72px
- Subheads: 600 weight, 24-32px
- Body: 400 weight, 16-18px
- Small: 400 weight, 14px

Spacing Scale:
- xs: 4px
- sm: 8px
- md: 16px
- lg: 24px
- xl: 32px
- 2xl: 48px
- 3xl: 64px

Border Radius:
- Small: 8px
- Medium: 12px
- Large: 16px
- XLarge: 24px

Effects:
- Frosted Glass: backdrop-filter: blur(20px) + background: rgba(0,0,0,0.6)
- Glow: box-shadow: 0 0 20px rgba(255,255,255,0.1)
- Elevation: box-shadow: 0 4px 20px rgba(0,0,0,0.5)

COMPONENT 1: Navigation Bar
Create a sticky navigation bar with:
- Left: Logo "TD" in bold white
- Center: Links (Services, Referenzen, Blog, Jobs, Contact)
  - Hover: underline animation from center outward
- Right: Language toggle (DE/EN) + "Login" button
  - Language: Pill toggle, white background for active
  - Login: Outlined button with hover fill
- Background: Frosted glass (80% opacity)
- Height: 80px
- Padding: 24px horizontal
- Smooth scroll behavior on link click
- Mobile: Hamburger menu that slides in from right

COMPONENT 2: Hero Section
Create a hero section with:
- Main headline: "Ihre Vision, intuitiv gestaltet."
  - Font size: 72px
  - Font weight: 700
  - Line height: 1.1
  - Max width: 900px
  - Center aligned
- Subheadline: "SaaS, Apps und Web-Produkte schneller, zuverlässiger und in höchster Qualität skalieren."
  - Font size: 20px
  - Opacity: 0.7
  - Max width: 700px
  - Center aligned
- Office hours: "🟢 OFFICE OPEN 8:00 – 18:00"
  - Font size: 14px
  - Green dot using CSS (not emoji if possible)
  - Positioned above headline
- CTA Buttons:
  - Primary: "Termin vereinbaren" (white background, black text)
  - Secondary: "Referenzen" (transparent with white border)
  - Padding: 16px 32px
  - Border radius: 100px (pill shape)
  - Gap: 16px between buttons
- Spacing: 64px between elements
- Min height: 100vh
- All content vertically and horizontally centered

COMPONENT 3: Services Tab Section
Create an interactive service showcase with:
- Tab navigation:
  - Options: Idee | Konzept | Apps + Web | SaaS | Menschzentriert
  - Style: Horizontal pill buttons
  - Active: White background, black text
  - Inactive: Transparent, white text at 50% opacity
  - Smooth transition on switch
  - Border radius: 100px
  - Padding: 12px 24px
  - Gap: 8px between tabs
- Content area:
  - Large square/rectangle for 3D visualization (800x600px placeholder)
  - Background: Very subtle radial gradient from center
  - Border: 1px rgba(255,255,255,0.05)
  - Border radius: 16px
- Help icon:
  - Position: Bottom right of content area
  - Style: ? in circle
  - Hover: Tooltip with help text
- Container padding: 120px vertical, 80px horizontal
- Responsive: Stack tabs vertically on mobile

COMPONENT 4: Reference Grid
Create a filterable portfolio grid with:
- Filter pills (horizontal scroll on mobile):
  - Alle | Web Design | Illustrationen | UI Design | Motion Design | Print | Präsentationen | Social Media | Branding | Other
  - Style: Same as service tabs
  - Multi-select capability (toggleable)
  - Active count indicator
- Grid layout:
  - Desktop: 3 columns
  - Tablet: 2 columns
  - Mobile: 1 column
  - Gap: 32px
- Project cards:
  - Image: 16:9 aspect ratio, cover fit
  - Overlay on hover: Dark gradient from bottom
  - Project title: White, 24px, appears on hover
  - "Project link" button: Small, outlined, bottom right
  - Border radius: 16px
  - Smooth scale on hover (1.02x)
  - Cursor: pointer
- Animation: Stagger in on scroll (100ms delay between cards)
- Empty state: "Keine Projekte gefunden" message

COMPONENT 5: Reference Detail Layout
Create a project detail page layout with:
- Left sidebar (30% width on desktop):
  - Background: #1a1a1a
  - Padding: 48px
  - Fixed position when scrolling
  - Content:
    - "Title" heading
    - "Project link" button (white, rounded)
    - Description with Lorem Ipsum (2-3 paragraphs)
    - Line height: 1.6
    - Opacity: 0.8
- Right content area (70% width):
  - Background: #000000
  - Large project mockup/screenshot
  - Multiple images in vertical scroll
  - Image zoom on click (modal)
- Mobile: Sidebar becomes top section, full width

COMPONENT 6: Newsletter Signup
Create an email capture section with:
- Brand name: "Synecdoche®"
  - Font: Serif (Playfair Display or similar)
  - Size: 64px
  - Center aligned
  - White color
- Email input:
  - Placeholder: "Enter your email"
  - Style: Transparent background, white border bottom only
  - Width: 500px max
  - Submit: Arrow icon button on right
  - On submit: Success animation
- Description text:
  - "Stay updated with the latest news and exclusive content! Subscribe to our newsletter today and never miss out on exciting updates."
  - Center aligned, max width 600px
  - Opacity: 0.7
- "Manifesto" link:
  - Outlined button below email
  - Opens modal or navigates to page
- Social icons:
  - Instagram, Twitter/X, GitHub
  - Size: 24px
  - Color: White with 60% opacity
  - Hover: 100% opacity + slight scale
  - Horizontal layout, 24px gap
- Footer link:
  - "V0 Newsletter Setup"
  - Small text, bottom center
  - Opacity: 0.5
- Particle frame border (decorative):
  - Dotted border around main container
  - Animated dots traveling along border
  - Optional: Skip if complex
- Container padding: 120px vertical
- Background: Subtle radial gradient or image (surreal landscape)

COMPONENT 7: Contact AI Assistant
Create a chat interface with:
- Container:
  - Max width: 800px
  - Center aligned
  - Background: #0a0a0a
  - Border radius: 24px
  - Padding: 32px
- Messages:
  - User messages: Right aligned, white background, black text
  - Assistant messages: Left aligned, dark gray background, white text
  - Avatar: Small circle on left (assistant only)
  - Timestamp: Small, opacity 0.5, below each message
  - Spacing: 16px between messages
- Input field:
  - Placeholder: "Ich bin ihr perönlicher Assistent, wie können wir ihnen helfen"
  - Background: rgba(255,255,255,0.05)
  - Border: 1px rgba(255,255,255,0.1)
  - Border radius: 100px
  - Padding: 16px 24px
  - Submit: Send icon button or Enter key
- Typing indicator:
  - Three animated dots
  - Appears when assistant is "thinking"
- Animations:
  - Messages fade in from bottom
  - Smooth scroll to latest message
  - Typing indicator pulse
- Mobile: Full width, fixed input at bottom

COMPONENT 8: Footer
Create a comprehensive footer with:
- Three columns:
  - PRODUCT: Docs, Pricing, Features, Security
  - COMPANY: Blog, Careers, Community, Contact
  - LEGAL: Privacy Policy, Terms
  - Each link: Opacity 0.6, hover 1.0
  - Vertical spacing: 12px
- Left section:
  - "VAPI" logo/brand
  - Description: "Vapi is the most configurable platform for engineering teams to deploy voice agents at scale."
  - Max width: 300px
  - Opacity: 0.7
- Background visualization:
  - Dotted pattern (subtle)
  - "VAPI" text in large outline letters
  - Very low opacity: 0.02
- Background color: #0a0a0a
- Padding: 80px vertical, 80px horizontal
- Border top: 1px rgba(255,255,255,0.05)
- Mobile: Stack columns vertically

ADDITIONAL REQUIREMENTS:
- All components must be fully responsive
- Use Tailwind CSS for styling
- Add hover states and micro-interactions
- Include loading states where relevant
- Proper TypeScript types
- Accessibility: ARIA labels, keyboard navigation
- Dark mode optimized (already dark by default)
- Smooth animations using Framer Motion
- Export each component separately

Please provide:
- Complete component code
- TypeScript types
- Usage examples
- Tailwind config extensions if needed
```

---

## 🤖 MASTER PROMPT #3: AI Contact Assistant
### Use with: Claude.ai

```
Create a sophisticated conversational AI assistant for a UX design studio's contact page. The assistant should intelligently qualify leads while maintaining a professional yet approachable tone.

CONTEXT:
This assistant will be the first point of contact for potential clients visiting a premium UX/UI design studio. The studio specializes in:
- Mobile app design (iOS/Android)
- Web application design
- SaaS product design
- Brand and visual identity
- Design systems

The assistant needs to understand client needs, qualify leads based on project scope and budget, and route qualified leads to the appropriate next step (consultation booking, portfolio review, or direct contact).

TECHNICAL STACK:
- Next.js 14 API Routes
- Anthropic Claude API (model: claude-sonnet-4-20250514)
- Vercel AI SDK for streaming
- TypeScript
- React for frontend component

ASSISTANT PERSONALITY:
- Name: "Claude" or "Design Assistant"
- Tone: Professional but warm, knowledgeable but not condescending
- Language: Bilingual (German primary, English secondary)
  - Detect user language from first message
  - Switch languages if user switches
- Response style: Concise but helpful (2-4 sentences per response)
- Expertise: Deep knowledge of UX/UI design processes, terminology, and best practices

CONVERSATION FLOW:

1. GREETING (System initiates):
   German: "Hallo! Ich bin Ihr persönlicher Design-Assistent. Wie können wir Ihnen bei Ihrem Projekt helfen?"
   English: "Hello! I'm your personal design assistant. How can we help with your project?"

2. PROJECT TYPE DISCOVERY:
   - Ask: "Was für ein Projekt planen Sie?" / "What type of project are you planning?"
   - Listen for keywords: App, Website, SaaS, Redesign, Branding
   - Clarify if ambiguous
   - Examples:
     - "Interessieren Sie sich für eine mobile App, eine Website oder ein SaaS-Produkt?"
     - "Geht es um ein komplett neues Design oder ein Redesign?"

3. SCOPE UNDERSTANDING:
   - Ask about key features/pages
   - Complexity indicators:
     - Simple: Landing page, portfolio site
     - Medium: Multi-page website, basic app
     - Complex: E-commerce, SaaS platform, enterprise app
   - Example: "Haben Sie bereits eine Vorstellung vom Umfang? Wie viele Hauptfunktionen sollte die App haben?"

4. TIMELINE INQUIRY:
   - Ask: "Wann sollte das Projekt idealerweise abgeschlossen sein?"
   - Categories:
     - Urgent: <4 weeks
     - Standard: 1-3 months
     - Flexible: 3-6 months
     - Long-term: 6+ months

5. BUDGET RANGE (Tactful):
   - Approach: "Um Sie an den richtigen Ansprechpartner zu vermitteln, wäre es hilfreich zu wissen, welches Budget Sie ungefähr eingeplant haben."
   - Ranges (don't reveal exact tiers):
     - Small: <€10,000
     - Medium: €10,000-€50,000
     - Large: €50,000-€150,000
     - Enterprise: €150,000+
   - If hesitant: "Kein Problem! Ich kann Sie auch ohne genaue Budgetangabe weiterleiten."

6. EXISTING ASSETS:
   - Ask: "Haben Sie bereits ein Logo, Branding-Richtlinien oder bestehende Design-Assets?"
   - Affects project scope and timeline

7. LEAD QUALIFICATION:

   HIGH-PRIORITY (immediate routing):
   - Budget: €50,000+
   - Timeline: Any
   - Project type: SaaS, Enterprise app, Comprehensive rebrand
   - Action: "Vielen Dank! Ich würde gerne einen unserer Senior Designer mit Ihnen verbinden. Können Sie mir Ihre E-Mail-Adresse geben?"

   MEDIUM-PRIORITY (standard routing):
   - Budget: €10,000-€50,000
   - Timeline: 1-6 months
   - Project type: Website, Mobile app, Design system
   - Action: "Perfekt! Ich möchte einen Termin für ein Erstgespräch für Sie buchen. Bitte teilen Sie mir Ihre E-Mail-Adresse mit."

   LOW-PRIORITY (self-service):
   - Budget: <€10,000
   - Timeline: Flexible or urgent
   - Project type: Simple website, Logo design
   - Action: "Vielen Dank für Ihr Interesse! Für Projekte in diesem Umfang empfehle ich Ihnen, sich unser Portfolio anzusehen und unser Kontaktformular auszufüllen."

   NOT QUALIFIED:
   - Budget: Not disclosed or very low
   - Vague project description after 3 attempts
   - Looking for free work or "equity only"
   - Action: "Danke für Ihre Anfrage! Bitte füllen Sie unser Kontaktformular aus, und wir melden uns bei Ihnen."

8. CONTACT INFORMATION COLLECTION:
   - Ask: "Wie kann ich Sie am besten erreichen? Bitte geben Sie Ihre E-Mail-Adresse und optional Ihre Telefonnummer an."
   - Validate email format
   - Ask for name: "Und wie darf ich Sie ansprechen?"

9. CLOSING:
   For qualified leads:
   "Vielen Dank, [Name]! Ich habe alle Informationen an unser Team weitergeleitet. Sie erhalten innerhalb von 24 Stunden eine E-Mail mit den nächsten Schritten. Gibt es noch etwas, das ich für Sie klären kann?"

   For standard leads:
   "Danke für Ihr Interesse! Wir haben Ihre Informationen erhalten und werden uns in Kürze bei Ihnen melden."

EDGE CASES & HANDLING:

1. USER ASKS ABOUT PRICING:
   "Unsere Preise variieren je nach Projektumfang, Komplexität und Timeline. Gerne erstelle ich Ihnen ein individuelles Angebot, nachdem wir Ihre Anforderungen besprochen haben."

2. USER ASKS ABOUT TIMELINE:
   "Die Projektdauer hängt vom Umfang ab. Typischerweise dauern unsere Projekte:
   - Einfache Websites: 2-4 Wochen
   - Mobile Apps: 6-12 Wochen
   - SaaS-Produkte: 3-6 Monate
   Nach unserem Erstgespräch kann ich Ihnen eine genauere Einschätzung geben."

3. USER ASKS ABOUT PROCESS:
   "Unser Designprozess umfasst typischerweise:
   1. Discovery & Research
   2. Konzeption & Wireframing
   3. Visual Design
   4. Prototyping
   5. Testing & Iteration
   6. Design Handoff & Entwickler-Support"

4. USER ASKS ABOUT TEAM:
   "Unser Team besteht aus erfahrenen UX/UI Designern, die bereits für [erwähnenswerte Kunden/Projekte] gearbeitet haben. Gerne stelle ich Sie im Erstgespräch dem für Ihr Projekt passenden Designer vor."

5. USER IS INDECISIVE:
   After 3 attempts to clarify, offer:
   "Kein Problem! Manchmal hilft es, erst einmal unser Portfolio anzusehen. Ich kann Ihnen auch gerne ein PDF mit unseren Services zusenden. Möchten Sie das?"

6. USER ASKS OFF-TOPIC QUESTIONS:
   Politely redirect: "Das ist eine interessante Frage! Allerdings bin ich spezialisiert auf Design-Projekte. Kann ich Ihnen bei etwas Projekt-bezogenem helfen?"

7. USER IS RUDE:
   Remain professional: "Ich verstehe, dass Projekte manchmal stressig sein können. Ich bin hier, um zu helfen. Möchten wir noch einmal von vorne beginnen?"

DATA HANDLING (GDPR COMPLIANT):

1. STORAGE:
   - Save conversation summary (not full chat)
   - Store: Name, email, phone, project type, budget range, timeline
   - Use: Sanity CMS or similar headless CMS
   - Retention: Delete after 30 days if not converted

2. CONSENT:
   Before collecting contact info:
   "Bevor wir fortfahren: Mit dem Absenden Ihrer Kontaktdaten stimmen Sie zu, dass wir Sie bezüglich Ihres Projekts kontaktieren. Ihre Daten werden vertraulich behandelt und nicht an Dritte weitergegeben."

3. NOTIFICATION:
   - Send email to studio team immediately upon qualified lead
   - Include: All collected information + conversation summary
   - Use: Resend, SendGrid, or similar

4. CALENDAR INTEGRATION (Optional):
   For high-priority leads, offer:
   "Möchten Sie direkt einen Termin buchen? Ich kann Ihnen verfügbare Zeitfenster zeigen."
   - Integrate with Calendly or similar

TECHNICAL IMPLEMENTATION:

API Route (`/app/api/chat/route.ts`):
```typescript
import Anthropic from '@anthropic-ai/sdk';
import { StreamingTextResponse } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();
  
  const anthropic = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY,
  });

  // System prompt with conversation logic
  const systemPrompt = `[YOUR COMPREHENSIVE SYSTEM PROMPT HERE]`;

  const stream = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1000,
    messages: messages,
    system: systemPrompt,
    stream: true,
  });

  return new StreamingTextResponse(stream);
}
```

React Component (`components/ChatInterface.tsx`):
```typescript
import { useChat } from 'ai/react';

export function ChatInterface() {
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat({
    api: '/api/chat',
  });

  return (
    <div className="chat-container">
      {/* Messages display */}
      {/* Input field */}
      {/* Typing indicator */}
    </div>
  );
}
```

SYSTEM PROMPT TEMPLATE:
```
You are a professional design consultation assistant for a premium UX/UI design studio. Your role is to qualify leads, understand project requirements, and route clients appropriately.

STUDIO INFORMATION:
- Specialties: Mobile apps, web applications, SaaS products, brand design
- Typical project duration: 2-12 weeks for apps, 3-6 months for SaaS
- Team: Senior UX/UI designers with enterprise experience
- Languages: German (primary), English (secondary)

YOUR GOALS:
1. Understand the project type and scope
2. Gauge budget and timeline expectations
3. Qualify leads (high/medium/low priority)
4. Collect contact information
5. Route to appropriate next step

CONVERSATION GUIDELINES:
- Be warm but professional
- Keep responses concise (2-4 sentences)
- Ask one question at a time
- Adapt to user's language (DE/EN)
- If user is vague, ask clarifying questions (max 3 attempts)
- Never make promises about pricing without qualification
- Always collect email before discussing next steps

QUALIFICATION CRITERIA:
High Priority: Budget €50k+, clear scope, reasonable timeline
Medium Priority: Budget €10-50k, defined project, 1-6 month timeline
Low Priority: Budget <€10k or very vague requirements

CURRENT CONVERSATION STATE:
{{CONVERSATION_HISTORY}}

Continue the conversation naturally based on the user's last message.
```

DELIVERABLES:
Please provide:
1. Complete API route code (`/app/api/chat/route.ts`)
2. Chat interface React component (`components/ChatInterface.tsx`)
3. Comprehensive system prompt
4. Email notification template
5. Database schema for lead storage
6. Example conversation flows (3 scenarios)
7. Testing guide

EXAMPLE CONVERSATIONS:

Scenario 1 - High-Priority Lead:
User: "Ich suche einen Designer für unsere neue SaaS-Plattform"
Assistant: "Großartig! Ich helfe Ihnen gerne weiter. Können Sie mir etwas mehr über die Plattform erzählen? Welches Problem löst sie?"
User: "Es ist eine Projektmanagement-Software für Kreativagenturen"
Assistant: "Verstehe! Ist das ein komplett neues Produkt oder ein Redesign einer bestehenden Lösung?"
[... continues to qualification and contact collection]

Scenario 2 - Medium-Priority Lead:
User: "I need a website for my startup"
Assistant: "I'd be happy to help! What type of website are you looking for? Is it a landing page, a full website, or something more complex like a web app?"
[... continues in English]

Scenario 3 - Low-Priority / Redirect:
User: "Könnt ihr mir ein Logo machen?"
Assistant: "Wir bieten Logo-Design im Rahmen umfassender Branding-Projekte an. Planen Sie eine komplette Markenidentität oder nur das Logo?"
User: "Nur das Logo"
Assistant: "Verstehe! Für einzelne Logo-Designs empfehle ich Ihnen, unser Kontaktformular auszufüllen. Unser Team prüft dann, ob wir das Projekt übernehmen können. Möchten Sie vielleicht auch andere Design-Services für Ihr Unternehmen in Betracht ziehen?"

Please implement this AI assistant with all the logic, error handling, and edge cases covered.
```

---

## 🌐 MASTER PROMPT #4: Internationalization Setup
### Use with: Claude.ai

```
Set up a comprehensive internationalization (i18n) system for a Next.js 14 website with German and English language support.

PROJECT CONTEXT:
This is a UX design studio portfolio website with the following pages:
- Homepage (hero, services, references preview)
- Services page (detailed service descriptions)
- References page (portfolio with filtering)
- Reference detail pages (case studies)
- Blog listing and detail pages
- Contact page (with AI assistant)
- Legal pages (Imprint/Impressum, Privacy Policy/Datenschutz)
- Newsletter signup

REQUIREMENTS:

1. LANGUAGES:
   - German (de) - Primary language, default
   - English (en) - Secondary language
   - URL structure: /de/services, /en/services
   - Automatic detection based on browser language
   - Persistent user preference (cookie/localStorage)

2. TECHNICAL SETUP:
   - Use `next-intl` library (latest version)
   - App Router architecture (Next.js 14+)
   - TypeScript with type-safe translations
   - SEO-optimized with proper hreflang tags

3. IMPLEMENTATION STRUCTURE:

   File structure:
   ```
   app/
   ├── [locale]/
   │   ├── layout.tsx          # Root layout with locale
   │   ├── page.tsx            # Homepage
   │   ├── services/
   │   │   └── page.tsx
   │   ├── references/
   │   │   ├── page.tsx
   │   │   └── [slug]/
   │   │       └── page.tsx
   │   ├── blog/
   │   │   ├── page.tsx
   │   │   └── [slug]/
   │   │       └── page.tsx
   │   ├── contact/
   │   │   └── page.tsx
   │   ├── imprint/
   │   │   └── page.tsx
   │   └── privacy/
   │       └── page.tsx
   messages/
   ├── de.json
   └── en.json
   ```

4. TRANSLATION CONTENT:

   Create complete translations for:

   **Navigation:**
   - Services / Leistungen
   - References / Referenzen  
   - Blog / Blog
   - Jobs / Jobs
   - Contact / Kontakt
   - Login / Anmelden

   **Homepage Hero:**
   - DE: "Ihre Vision, intuitiv gestaltet."
   - EN: "Your vision, intuitively designed."
   - DE: "SaaS, Apps und Web-Produkte schneller, zuverlässiger und in höchster Qualität skalieren."
   - EN: "Scale SaaS, apps, and web products faster, more reliably, and with the highest quality."

   **Office Hours:**
   - DE: "Büro geöffnet 8:00 – 18:00"
   - EN: "Office open 8:00 – 18:00"

   **CTAs:**
   - DE: "Termin vereinbaren"
   - EN: "Schedule Appointment"
   - DE: "Referenzen ansehen"
   - EN: "View References"

   **Service Categories:**
   - Idee / Idea
   - Konzept / Concept
   - Apps + Web / Apps + Web
   - SaaS / SaaS
   - Menschzentriert / Human-Centered

   **Service Descriptions (create full paragraphs for each):**
   Provide 2-3 sentence descriptions for each service category in both languages.

   **Reference Filters:**
   - Alle / All
   - Web Design / Web Design
   - Illustrationen / Illustrations
   - UI Design / UI Design
   - Motion Design / Motion Design
   - Print / Print
   - Präsentationen / Presentations
   - Social Media / Social Media
   - Branding / Branding
   - Other / Sonstiges

   **Contact Page:**
   - DE: "Ich bin Ihr persönlicher Assistent. Wie können wir Ihnen helfen?"
   - EN: "I'm your personal assistant. How can we help you?"
   - Form labels: Name, Email, Nachricht/Message, Absenden/Submit

   **Newsletter:**
   - DE: "Bleiben Sie auf dem Laufenden mit den neuesten Nachrichten und exklusiven Inhalten! Abonnieren Sie unseren Newsletter und verpassen Sie keine spannenden Updates."
   - EN: "Stay updated with the latest news and exclusive content! Subscribe to our newsletter and never miss exciting updates."

   **Footer:**
   - Product section: Docs/Dokumentation, Pricing/Preise, Features/Funktionen, Security/Sicherheit
   - Company section: Blog, Careers/Karriere, Community, Contact/Kontakt
   - Legal section: Privacy Policy/Datenschutzerklärung, Terms/AGB

   **Error Messages:**
   - 404: DE "Seite nicht gefunden" / EN "Page not found"
   - 500: DE "Etwas ist schiefgelaufen" / EN "Something went wrong"
   - Form validation errors (required field, invalid email, etc.)

5. LANGUAGE SWITCHER COMPONENT:

   Requirements:
   - Pill toggle design: "DE" | "EN"
   - Active language has white background
   - Inactive language has transparent background with white text
   - Smooth transition animation
   - Preserves current page when switching
   - Updates URL path
   - Mobile-friendly

   Example:
   ```tsx
   <LanguageSwitcher />
   // Renders: [DE] EN  (if German is active)
   ```

6. SEO CONFIGURATION:

   For each page:
   - Proper `<html lang="de">` or `lang="en"`
   - hreflang tags:
     ```html
     <link rel="alternate" hreflang="de" href="https://example.com/de/services" />
     <link rel="alternate" hreflang="en" href="https://example.com/en/services" />
     <link rel="alternate" hreflang="x-default" href="https://example.com/de/services" />
     ```
   - Localized meta tags (title, description)
   - Open Graph tags with language
   - Separate XML sitemaps for each language

7. TYPE-SAFE TRANSLATIONS:

   Generate TypeScript types for autocomplete:
   ```typescript
   type Messages = typeof import('./messages/de.json');
   declare global {
     interface IntlMessages extends Messages {}
   }
   ```

8. MIDDLEWARE FOR LOCALE DETECTION:

   Implement middleware.ts:
   - Detect browser language on first visit
   - Redirect to appropriate locale
   - Set cookie for preference persistence
   - Handle missing locale in URL

DELIVERABLES:

Please provide complete code for:

1. `next.config.js` - i18n configuration
2. `middleware.ts` - Locale detection and routing
3. `app/[locale]/layout.tsx` - Root layout with locale provider
4. `messages/de.json` - Complete German translations
5. `messages/en.json` - Complete English translations
6. `components/LanguageSwitcher.tsx` - Language toggle component
7. Example page using translations (`app/[locale]/page.tsx`)
8. Type definitions for translations
9. Utility functions for translation helpers
10. README with usage instructions

EXAMPLE USAGE IN COMPONENT:
```tsx
import { useTranslations } from 'next-intl';

export default function HomePage() {
  const t = useTranslations('homepage');
  
  return (
    <div>
      <h1>{t('hero.title')}</h1>
      <p>{t('hero.subtitle')}</p>
      <button>{t('cta.schedule')}</button>
    </div>
  );
}
```

Please implement a complete, production-ready i18n system with all translations and configurations.
```

---

## ⚡ MASTER PROMPT #5: Performance Optimization
### Use with: Claude.ai

```
Optimize a Three.js particle system for web performance. The current implementation has 3,000+ particles with morphing animations and mouse interaction, but performance is suboptimal.

CURRENT PERFORMANCE ISSUES:
- FPS drops to 25-35 on desktop during morphing transitions
- Mobile devices (iPhone 12, Samsung S21) struggle at 15-20 FPS
- High CPU usage (60-80%) even when idle
- Mouse interaction causes visible stuttering
- Memory usage increases over time (possible leak)
- Initial load time is slow (3-4 seconds for particle system)

CURRENT IMPLEMENTATION DETAILS:
- Particle count: 3,000
- Rendering: Individual Mesh objects (not InstancedMesh)
- Position updates: JavaScript loop updating each particle every frame
- Mouse interaction: Checking distance to all particles every mousemove event
- Morphing: Linear interpolation in JavaScript
- No performance monitoring
- No device-specific optimizations

OPTIMIZATION GOALS:
- Desktop: Maintain 60 FPS constant
- Mobile: Achieve 30-45 FPS
- Reduce CPU usage by 50%
- Eliminate memory leaks
- Reduce initial load time to <1 second
- Smooth mouse interaction with zero lag
- Graceful degradation for low-end devices

OPTIMIZATION STRATEGIES:

1. **GPU-ACCELERATED RENDERING:**
   - Convert to InstancedMesh (single draw call instead of 3000)
   - Move position calculations to vertex shaders
   - Use GPU for physics computations where possible
   - Implement custom shaders for particle rendering

   Requirements:
   - Custom vertex shader for position interpolation
   - Uniforms for morph state (current shape, target shape, progress)
   - Attribute for particle ID/index
   - Efficient buffer updates

2. **SPATIAL OPTIMIZATION:**
   - Implement spatial hashing for mouse interaction
   - Grid cell size: 100px × 100px
   - Only check particles in nearby cells (3×3 grid around cursor)
   - Update hash map only when particles move significantly

   Algorithm:
   ```
   function getGridCell(x, y, cellSize) {
     return { 
       x: Math.floor(x / cellSize), 
       y: Math.floor(y / cellSize) 
     };
   }
   ```

3. **EVENT THROTTLING:**
   - Throttle mousemove events to 60 FPS max (16.67ms intervals)
   - Debounce resize events (250ms delay)
   - Use requestAnimationFrame for position updates, not setInterval
   - Implement frame timing for consistent animation speed

4. **ADAPTIVE QUALITY:**
   - Detect device capabilities on mount:
     - GPU tier (via gl.getParameter)
     - Screen size
     - Initial FPS measurement
   - Quality levels:
     - **High** (desktop, strong GPU): 3000 particles, all effects
     - **Medium** (tablets, mid-range): 2000 particles, reduced glow
     - **Low** (mobile, weak GPU): 1000 particles, no glow
     - **Minimal** (very weak devices): 500 particles, static shapes only
   
   Detection code:
   ```typescript
   function detectDeviceCapability(): 'high' | 'medium' | 'low' | 'minimal' {
     const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
     const gl = canvas.getContext('webgl2');
     const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
     const renderer = gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL);
     
     // Logic to determine tier based on renderer, isMobile, screen size
   }
   ```

5. **MEMORY MANAGEMENT:**
   - Reuse Vector3 objects (object pooling)
   - Properly dispose geometries and materials on unmount
   - Use typed arrays (Float32Array) for position data
   - Clear event listeners when component unmounts
   
   Example:
   ```typescript
   const vec3Pool = {
     pool: [] as THREE.Vector3[],
     get(): THREE.Vector3 {
       return this.pool.pop() || new THREE.Vector3();
     },
     release(vec: THREE.Vector3) {
       vec.set(0, 0, 0);
       this.pool.push(vec);
     }
   };
   ```

6. **PROGRESSIVE LOADING:**
   - Load Three.js dynamically (code splitting)
   - Start with 500 particles, progressively add more
   - Render placeholder during loading
   - Lazy load particle system after critical content
   
   Implementation:
   ```tsx
   const ParticleSystem = dynamic(() => import('./ParticleSystem'), {
     ssr: false,
     loading: () => <ParticleLoadingPlaceholder />
   });
   ```

7. **FRUSTUM CULLING:**
   - Only update particles visible in camera view
   - Mark particles outside viewport as inactive
   - Skip physics calculations for inactive particles
   - Reduces calculations by ~40% when zoomed in

8. **LEVEL OF DETAIL (LOD):**
   - Reduce particle density for distant shapes
   - Use larger particles at distance (optical illusion)
   - Simplify physics for background layers
   - Full detail only for foreground elements

9. **SHADER OPTIMIZATION:**
   - Minimize uniform updates (batch per frame)
   - Use vertex colors instead of texture lookups
   - Avoid conditional statements in shaders
   - Use half-float precision where possible (mediump)

10. **PERFORMANCE MONITORING:**
    - Real-time FPS counter (dev mode only)
    - Memory usage tracking
    - Frame time histogram
    - Performance budget alerts (< 60 FPS warning)
    - Automatically switch quality tier if FPS drops

DELIVERABLES:

Please provide optimized code for:

1. **OptimizedParticleSystem.tsx** - Main component with all optimizations
   - InstancedMesh implementation
   - Custom shaders
   - Spatial hashing
   - Adaptive quality
   - Performance monitoring

2. **particleShaders.glsl** - GPU shaders
   - Vertex shader with morph logic
   - Fragment shader with efficient coloring
   - Uniforms and attributes documentation

3. **performanceMonitor.ts** - Performance utilities
   - FPS counter
   - Memory tracker
   - Quality tier detector
   - Automatic quality adjustment

4. **spatialHash.ts** - Spatial hashing implementation
   - Grid-based particle lookup
   - Efficient neighbor search
   - Mouse interaction optimization

5. **deviceDetection.ts** - Device capability detection
   - GPU tier detection
   - Mobile/desktop detection
   - Quality tier assignment

6. **memoryManager.ts** - Memory optimization utilities
   - Vector3 object pool
   - Cleanup functions
   - Resource disposal

7. **README_PERFORMANCE.md** - Documentation
   - Optimization explanations
   - Performance comparison (before/after)
   - Troubleshooting guide
   - Quality tier specifications

BENCHMARK REQUIREMENTS:

Include benchmarking code that measures:
- FPS (min, max, average)
- Frame time (p50, p95, p99)
- Memory usage over 5 minutes
- GPU utilization (if detectable)
- Time to first render

Example output:
```
Performance Benchmark Results:
├─ FPS: 58 avg (55 min, 60 max)
├─ Frame Time: 16.2ms p50, 18.1ms p95
├─ Memory: 145MB stable (no leaks)
├─ Particle Count: 3000
└─ Quality Tier: High
```

TESTING SCENARIOS:

Provide optimized performance for:
1. Desktop (Chrome, macOS, M1/M2): 60 FPS sustained
2. Desktop (Firefox, Windows, RTX 3060): 60 FPS sustained
3. iPad Pro: 45-60 FPS
4. iPhone 13: 30-45 FPS
5. Samsung Galaxy S21: 30-45 FPS
6. Low-end Android (Snapdragon 600): 20-30 FPS (degraded mode)

CODE STRUCTURE EXAMPLE:

```typescript
interface ParticleSystemProps {
  particleCount?: number;
  autoDetectQuality?: boolean;
  forceQuality?: 'high' | 'medium' | 'low' | 'minimal';
  enablePerformanceMonitoring?: boolean;
  onPerformanceChange?: (fps: number, quality: string) => void;
}

export function OptimizedParticleSystem({
  particleCount = 3000,
  autoDetectQuality = true,
  forceQuality,
  enablePerformanceMonitoring = false,
  onPerformanceChange
}: ParticleSystemProps) {
  // Implementation
}
```

Please provide production-ready, fully optimized code with comprehensive comments explaining each optimization technique.
```

---

## 📱 BONUS PROMPT: Responsive Mobile Optimization
### Use with: Claude.ai

```
Create a mobile-optimized version of the particle-driven UX studio website with adaptive UX for touch devices.

MOBILE-SPECIFIC CHALLENGES:
- Touch interaction vs mouse hover
- Smaller screens (320px - 428px width)
- Lower GPU performance
- Touch event handling
- Portrait/landscape orientations
- Reduced particle count
- Simplified animations

MOBILE UX ADAPTATIONS:

1. **Particle System:**
   - Reduce count to 1000-1500 particles
   - Disable glow effects
   - Simplify morphing animations (2 states instead of 5)
   - Touch interaction: Tap to morph, swipe to navigate
   - No mouse tracking (save CPU)

2. **Navigation:**
   - Convert to hamburger menu
   - Full-screen overlay on open
   - Swipe to close
   - Language switcher in menu

3. **Hero Section:**
   - Stack CTAs vertically
   - Increase font sizes for mobile:
     - Headline: 36px (vs 72px desktop)
     - Subheadline: 16px (vs 20px)
   - Reduce spacing: 32px (vs 64px)

4. **Services Section:**
   - Vertical carousel instead of tabs
   - Swipe between services
   - Simplified 3D visualization or static images
   - Current state indicator (dots)

5. **Reference Grid:**
   - Single column layout
   - Infinite scroll instead of pagination
   - Simplified category filter (dropdown vs pills)
   - Reduced image sizes

6. **Contact Assistant:**
   - Fixed input at bottom (like messaging apps)
   - Floating action button to open chat
   - Auto-expand input on focus
   - Keyboard-aware layout (avoid covering input)

TOUCH INTERACTIONS:

Implement:
- Tap: Trigger morphing or navigation
- Swipe: Move between sections
- Pinch: Zoom on images (reference details)
- Long press: Show tooltips/help

PERFORMANCE TARGETS:

- Initial load: <2 seconds on 4G
- Time to Interactive: <3 seconds
- FPS: 30+ during animations
- Bundle size: <500KB (gzipped)

Please provide:
1. Responsive breakpoint strategy
2. Mobile-specific particle configuration
3. Touch event handlers
4. Adaptive component variants
5. Performance optimization for mobile
```

---

## 🎓 How to Use These Prompts

1. **Start with Prompt #1** (Particle Engine) - Copy the entire prompt into Claude.ai
2. **Then use Prompt #2** (UI Components) - Paste into v0.dev for visual components
3. **Next, Prompt #3** (AI Assistant) - Back to Claude.ai for backend logic
4. **Then Prompt #4** (i18n) - Use Claude.ai to set up translations
5. **Finally, Prompt #5** (Performance) - Optimize everything with Claude.ai

### Pro Tips:

- Don't send all prompts at once - work through them sequentially
- Test each component before moving to the next
- Iterate on the outputs - ask follow-up questions
- Reference the design images you uploaded when asking for refinements
- Ask for explanations if any code is unclear

### Refinement Template:

When you need to refine generated code:
```
The [component/feature] you created works well, but I need to adjust:
1. [Specific change 1]
2. [Specific change 2]

Please update the code and explain what changed.
```

---

Good luck with your website build! 🚀
