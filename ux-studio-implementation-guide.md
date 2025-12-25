# UX Design Studio Website - Complete Implementation Guide

## 🎯 Project Overview

A premium, particle-driven website for a UX/UI design studio specializing in SaaS, Apps, and Web design. The website uses WebGPU/Three.js particles as a living metaphor for the complexity of data forming into intuitive user experiences.

---

## 🎨 Design Philosophy

**Color Palette:**
- Primary Background: `#000000` (Pure Black)
- Accent Colors: White particles with rainbow gradients (cyan, magenta, yellow, purple)
- Text: High-contrast white with subtle opacity variations

**Typography:**
- Primary Font: Inter or Geist (Bold for headlines, Regular for body)
- Style: Bold, confident, minimal

**Particle Metaphor:**
- Particles = Complexity and Data Points
- Formation = Structure and Intuitive Design
- Interaction = User Engagement
- Morphing = Transformation and Adaptability

---

## 📋 Site Structure

### Pages Required:
1. **Hero Section** - Dynamic particle wave with main headline
2. **Services** - Interactive 3D particle morphing (5 states)
3. **References** - Portfolio grid with category filters
4. **Reference Detail** - Case study pages
5. **Blog** - Article listing and detail pages
6. **Contact** - AI assistant chat interface
7. **Newsletter Signup** - Email capture with particle frame
8. **Footer** - Links and legal pages
9. **Imprint** (Impressum)
10. **Data Privacy** (Datenschutz)

### Bilingual Support:
- German (DE) - Primary
- English (EN) - Secondary
- Language toggle in navigation

---

## 🛠️ Recommended Tech Stack

### Core Framework:
- **Next.js 14+** (App Router) - Modern React framework with SSR/SSG
- **TypeScript** - Type safety and better developer experience
- **Tailwind CSS** - Utility-first styling

### 3D & Particles:
- **Three.js** - 3D engine
- **React Three Fiber (R3F)** - React wrapper for Three.js
- **@react-three/drei** - Useful helpers for R3F

### Animation:
- **Framer Motion** - Page transitions and UI animations
- **@react-spring/three** - Spring physics for particle morphing

### Content Management:
- **Sanity CMS** or **Contentful** - Headless CMS for blog and references
- **next-intl** - Internationalization (i18n)

### AI Assistant:
- **Anthropic API** - Claude AI for contact assistant
- **Vercel AI SDK** - Streaming chat interface

### Deployment:
- **Vercel** - Optimal for Next.js with edge functions

---

## 🚀 Implementation Phases

### Phase 1: Foundation (Week 1)
1. Set up Next.js project with TypeScript
2. Configure Tailwind CSS with custom theme
3. Implement bilingual routing with next-intl
4. Create basic page structure and navigation

### Phase 2: Particle Engine (Week 2)
1. Build core particle system with Three.js
2. Implement 5 morphing states
3. Add mouse interaction and distortion effects
4. Optimize for 60fps performance

### Phase 3: Content & UI (Week 3)
1. Design and implement all UI components
2. Set up Headless CMS
3. Create blog and portfolio templates
4. Implement category filtering

### Phase 4: AI & Polish (Week 4)
1. Integrate Claude AI assistant
2. Add page transitions
3. Performance optimization
4. Cross-browser testing
5. Deploy to production

---

## 🤖 Master Prompts for AI Tools

### Prompt 1: For Claude.ai - Particle Engine Foundation

```
You are a Senior Creative Developer specializing in WebGL and Three.js. I need you to create an advanced particle morphing system for a UX design studio website.

CONTEXT:
I'm building a dark-themed portfolio website where particles serve as a visual metaphor for "complexity forming into intuitive design." The particles should be the central design element throughout the entire site.

TECHNICAL REQUIREMENTS:
- Framework: React Three Fiber (R3F) with Next.js 14
- Particle count: 3,000+ particles
- Performance target: 60fps on modern devices
- Must work with both mouse and touch interaction

PARTICLE BEHAVIOR:
1. **Base State**: Flowing multi-layered wave pattern (inspired by sine waves with varying amplitudes and frequencies)
2. **Mouse Interaction**: 
   - Particles within 100px radius get distorted/repelled
   - Smooth spring-based physics for natural movement
   - Particles return to formation when mouse moves away

MORPHING STATES (triggered by scroll or navigation):
The particles should smoothly transition between 5 distinct formations:

1. **"Idee" (Idea)** - Abstract flowing waves representing creative flow
2. **"Konzept" (Concept)** - Landscape/mountain peaks suggesting structure
3. **"Apps + Web"** - Split formation: left half forms mobile phone outline, right half shows wave pattern
4. **"SaaS"** - Desktop monitor/window interface outline with grid pattern
5. **"Menschzentriert" (Human-Centered)** - Stylized human silhouette

VISUAL SPECIFICATIONS:
- Particle size: 2-4px dots
- Colors: Rainbow gradient (cyan #00ffff, magenta #ff00ff, yellow #ffff00, white #ffffff)
- Opacity: 0.4-0.8 based on depth (z-axis)
- Background: Pure black (#000000)
- Glow effect: Subtle additive blending

ANIMATION REQUIREMENTS:
- Morphing duration: 2-3 seconds
- Easing: Spring physics (tension: 170, friction: 26)
- Particles should "flow" to new positions, not teleport
- Add subtle idle animation even in formed state (breathing effect)

TASKS:
1. Create the core `ParticleMorphEngine.tsx` component
2. Implement the coordinate calculation functions for each shape
3. Add GPU-based position interpolation for performance
4. Create a hook `useParticleState()` to manage transitions
5. Implement mouse interaction with spatial hashing for optimization
6. Add a debug mode to visualize particle positions and performance metrics

Please provide:
- Complete TypeScript code with detailed comments
- Performance optimization strategies
- Suggestions for mobile optimization
- Code for controlling transitions from parent components
```

---

### Prompt 2: For v0.dev - UI Components

```
Create a modern, dark-themed UI component library for a UX design studio website using shadcn/ui and Tailwind CSS.

DESIGN SYSTEM:
- Background: #000000 (pure black)
- Text: White with varying opacity (100%, 70%, 50%)
- Accent: Rainbow gradient particles
- Fonts: Inter (bold for headlines, regular for body)
- Border radius: 12-16px for cards
- Spacing: Generous whitespace

COMPONENTS NEEDED:

1. **Navigation Bar**
   - Logo on left (simple "TD" or studio name)
   - Center: Links (SERVICES, REFERENZEN, BLOG, JOBS, CONTACT)
   - Right: Language toggle (DE/EN) + LOGIN button
   - Frosted glass effect with backdrop blur
   - Sticky positioning

2. **Hero Section**
   - Large bold headline: "Ihre Vision, intuitiv gestaltet."
   - Subheadline: "SaaS, Apps und Web-Produkte schneller, zuverlässiger und in höchster Qualität skalieren."
   - Two CTA buttons: "Termin vereinbaren" (primary) + "Referenzen" (secondary)
   - Office hours indicator: "🟢 OFFICE OPEN 8:00 – 18:00"
   - All text overlays particle background

3. **Services Section**
   - Horizontal tab navigation: Idee | Konzept | Apps + Web | SaaS | Menschzentriert
   - Active tab has white background, pill shape
   - Large 3D particle visualization area (placeholder for now)
   - Help icon (?) in bottom right

4. **Reference Grid**
   - Category filter pills: Alle | Web Design | Illustrationen | UI Design | Motion Design | Print | Präsentationen | Social Media | Branding | Other
   - Grid of reference cards (3 columns on desktop)
   - Each card shows project title, link button
   - Hover effect: slight elevation + glow

5. **Reference Detail Page**
   - Left sidebar: Project title, "Project link" button, description with Lorem Ipsum
   - Right side: Large project screenshot/mockup
   - Dark sidebar (#1a1a1a), pure black main area

6. **Newsletter Signup**
   - Centered brand name "Synecdoche®" in elegant serif
   - Email input with arrow submit button
   - Descriptive text in white
   - "Manifesto" link button
   - Social icons: Instagram, Twitter/X, GitHub
   - "V0 Newsletter Setup" footer link
   - Particle frame border effect
   - Background: Surreal cloudy landscape image with dramatic lighting

7. **Contact AI Assistant**
   - Chat interface with message bubbles
   - Input field: "Ich bin ihr perönlicher Assistent, wie können wir ihnen helfen"
   - Animated typing indicator
   - Particle-based avatar or icon
   - Smooth message animations

8. **Footer**
   - Three columns: PRODUCT (Docs, Pricing, Features, Security) | COMPANY (Blog, Careers, Community, Contact) | LEGAL (Privacy Policy, Terms)
   - Brand description on left
   - Dark background (#0a0a0a)
   - Dotted pattern visualization
   - "VAPI" branding

Make all components responsive, accessible, and use proper TypeScript types.
```

---

### Prompt 3: For Claude.ai - AI Contact Assistant Integration

```
Create a conversational AI assistant for the contact page of a UX design studio website. The assistant should help qualify leads and understand how the studio can help potential clients.

REQUIREMENTS:

1. **Technology Stack**:
   - Next.js API Routes for backend
   - Anthropic Claude API (claude-sonnet-4-20250514)
   - Streaming responses with Vercel AI SDK
   - TypeScript

2. **Assistant Personality**:
   - Professional but friendly
   - Bilingual (German primary, English fallback)
   - Knowledgeable about UX/UI design services
   - Helps users articulate their needs

3. **Conversation Flow**:
   - Greeting: "Hallo! Ich bin Ihr persönlicher Assistent. Wie können wir Ihnen helfen?"
   - Ask about project type (App, Website, SaaS, Rebranding, etc.)
   - Inquire about timeline and budget range
   - Capture contact information
   - Schedule consultation if qualified

4. **Lead Qualification Criteria**:
   - Project scope (small, medium, large)
   - Budget range (under 10k, 10-50k, 50k+)
   - Timeline (urgent, 1-3 months, 3-6 months, 6+ months)
   - Industry sector
   - Existing brand assets (yes/no)

5. **Data Handling**:
   - Store conversation summary in CMS
   - Send notification email to studio
   - Optionally schedule calendar appointment
   - GDPR compliant data handling

6. **UI Integration**:
   - Typing indicators
   - Message bubbles (user vs assistant)
   - Smooth animations
   - Particle-themed interface elements
   - Mobile responsive

Please provide:
- API route code for `/api/chat`
- React component for the chat interface
- System prompt for the AI assistant
- Integration with email service (Resend or similar)
- Example conversation flow
```

---

### Prompt 4: For Claude.ai - Internationalization Setup

```
Set up a robust internationalization (i18n) system for a Next.js 14 app with the following requirements:

LANGUAGES:
- German (de) - Primary/default
- English (en) - Secondary

PAGES TO TRANSLATE:
- Homepage (hero text, services, CTA buttons)
- Services section (5 service categories + descriptions)
- References (category names, CTA text)
- Contact page (form labels, AI assistant messages)
- Footer (all navigation links)
- Legal pages (Imprint, Privacy Policy)

IMPLEMENTATION:
1. Use `next-intl` library
2. Create translation JSON files:
   - `messages/de.json`
   - `messages/en.json`

3. Key sections to translate:
   - Navigation menu
   - Hero section headline and subheadline
   - Service categories: Idee, Konzept, Apps + Web, SaaS, Menschzentriert
   - CTA buttons: "Termin vereinbaren", "Referenzen", etc.
   - Form labels and placeholders
   - Error messages
   - Footer links
   - SEO meta tags

4. Language switcher:
   - Button in top right of navigation
   - Current language highlighted
   - Preserves current page when switching
   - Updates URL path (/de/about vs /en/about)

5. SEO Considerations:
   - hreflang tags
   - Localized URLs
   - Separate sitemaps per language

Please provide:
- Next.js configuration for i18n routing
- Complete translation JSON files for all sections
- Language switcher component
- Example page using translations
- Middleware for locale detection
```

---

### Prompt 5: For Claude.ai - Performance Optimization

```
Optimize a Three.js particle system for web performance. The system has 3,000+ particles that morph between different shapes with mouse interaction.

CURRENT PERFORMANCE ISSUES:
- Frame rate drops to 30fps on mid-range devices
- High CPU usage during morphing animations
- Mobile devices struggle with particle count
- Mouse interaction causes stuttering

OPTIMIZATION GOALS:
- Maintain 60fps on desktop (modern browsers)
- 30-45fps on mobile devices
- Reduce CPU/GPU load by 40%
- Smooth mouse interaction with no lag

OPTIMIZATION STRATEGIES TO IMPLEMENT:

1. **GPU-Based Computation**:
   - Move particle position calculations to shaders
   - Use vertex shaders for morphing
   - Implement GPU-based physics

2. **Adaptive Quality**:
   - Detect device capabilities on load
   - Reduce particle count on mobile (1,500 particles)
   - Disable glow effects on low-end devices
   - Simplify mouse interaction on touch devices

3. **Efficient Updates**:
   - Use InstancedMesh for all particles
   - Implement spatial hashing for mouse interaction
   - Limit recalculation to visible particles only
   - Use requestAnimationFrame efficiently

4. **Memory Management**:
   - Reuse geometry and materials
   - Proper cleanup on unmount
   - Throttle mouse move events
   - Use object pooling for temporary vectors

5. **Code Splitting**:
   - Lazy load Three.js components
   - Load particle system after initial render
   - Progressive enhancement approach

6. **Measurement**:
   - Add FPS counter in dev mode
   - Monitor memory usage
   - Track GPU utilization
   - Log performance metrics

Please provide:
- Optimized particle system code
- Performance monitoring utilities
- Device detection logic
- Adaptive quality settings
- Before/after performance comparison guide
```

---

## 📦 Recommended File Structure

```
ux-studio-website/
├── app/
│   ├── [locale]/                    # i18n routing
│   │   ├── layout.tsx               # Root layout with particle background
│   │   ├── page.tsx                 # Homepage
│   │   ├── services/
│   │   │   └── page.tsx
│   │   ├── references/
│   │   │   ├── page.tsx             # Grid view
│   │   │   └── [slug]/
│   │   │       └── page.tsx         # Detail page
│   │   ├── blog/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/
│   │   │       └── page.tsx
│   │   ├── contact/
│   │   │   └── page.tsx
│   │   ├── imprint/
│   │   │   └── page.tsx
│   │   └── privacy/
│   │       └── page.tsx
│   └── api/
│       ├── chat/
│       │   └── route.ts             # AI assistant endpoint
│       └── newsletter/
│           └── route.ts
├── components/
│   ├── three/
│   │   ├── ParticleMorphEngine.tsx  # Core particle system
│   │   ├── ParticleBackground.tsx   # Scene wrapper
│   │   └── hooks/
│   │       └── useParticleState.ts
│   ├── ui/                          # shadcn/ui components
│   │   ├── navigation.tsx
│   │   ├── hero.tsx
│   │   ├── services-tabs.tsx
│   │   ├── reference-grid.tsx
│   │   ├── chat-interface.tsx
│   │   └── newsletter-signup.tsx
│   └── layout/
│       ├── Header.tsx
│       └── Footer.tsx
├── lib/
│   ├── sanity.ts                    # CMS client
│   ├── ai.ts                        # AI assistant logic
│   └── utils.ts
├── messages/                        # i18n translations
│   ├── de.json
│   └── en.json
├── public/
│   └── assets/
│       └── images/
├── styles/
│   └── globals.css
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 🎬 Step-by-Step Execution Plan

### Day 1-2: Project Setup
1. Run the foundational setup prompt with Claude
2. Initialize Next.js project with TypeScript
3. Configure Tailwind CSS with custom black theme
4. Set up i18n with next-intl
5. Create basic page routing structure

### Day 3-5: Particle System
1. Use Prompt 1 to generate particle engine
2. Test and refine particle morphing
3. Implement mouse interaction
4. Add the 5 morphing states
5. Optimize for performance (use Prompt 5)

### Day 6-8: UI Components
1. Use Prompt 2 with v0.dev for component generation
2. Integrate components into Next.js pages
3. Add Framer Motion page transitions
4. Implement responsive layouts
5. Test across devices

### Day 9-11: Content Management
1. Set up Sanity CMS (or Contentful)
2. Create content schemas for blog and references
3. Build template pages
4. Implement category filtering
5. Add reference detail pages

### Day 12-14: AI Assistant & Features
1. Use Prompt 3 to create AI assistant
2. Integrate with contact page
3. Add newsletter signup functionality
4. Create legal pages (Imprint, Privacy)
5. Test conversation flows

### Day 15-16: Testing & Optimization
1. Cross-browser testing
2. Mobile optimization
3. Performance audit
4. Accessibility check (WCAG AA)
5. SEO optimization

### Day 17-18: Deployment
1. Deploy to Vercel
2. Configure custom domain
3. Set up analytics
4. Final QA
5. Launch!

---

## 🔍 Quality Checklist

### Performance
- [ ] 60fps on desktop during particle animations
- [ ] 30+ fps on mobile devices
- [ ] Lighthouse score 90+ (Performance)
- [ ] First Contentful Paint < 1.5s
- [ ] Largest Contentful Paint < 2.5s

### Functionality
- [ ] All 5 particle morphing states working
- [ ] Smooth transitions between shapes
- [ ] Mouse interaction responsive
- [ ] Language switching preserves state
- [ ] AI assistant conversation flows properly
- [ ] Newsletter signup functional
- [ ] Reference filtering works
- [ ] Blog posts load correctly

### Accessibility
- [ ] Keyboard navigation works throughout
- [ ] Screen reader compatible
- [ ] Sufficient color contrast (black/white)
- [ ] Focus indicators visible
- [ ] Alt text for all images
- [ ] ARIA labels where needed

### Responsive Design
- [ ] Mobile (320px - 767px)
- [ ] Tablet (768px - 1023px)
- [ ] Desktop (1024px+)
- [ ] Ultra-wide (1920px+)

### Browser Support
- [ ] Chrome/Edge (latest 2 versions)
- [ ] Firefox (latest 2 versions)
- [ ] Safari (latest 2 versions)
- [ ] Mobile Safari (iOS 14+)
- [ ] Chrome Mobile (Android 10+)

### SEO
- [ ] Meta tags configured
- [ ] Open Graph images
- [ ] XML sitemap
- [ ] robots.txt
- [ ] hreflang tags for i18n
- [ ] Structured data (JSON-LD)

---

## 💡 Pro Tips

### For Best Results:

1. **Start Simple, Build Complex**
   - Begin with a basic particle system (500 particles)
   - Test morphing with 2 shapes first
   - Add complexity incrementally

2. **Use v0.dev for Visual Components**
   - Great for navigation, cards, forms
   - Export to code and customize
   - Faster than coding from scratch

3. **Use Claude for Complex Logic**
   - Particle physics calculations
   - AI assistant conversation flow
   - Performance optimization
   - Complex state management

4. **Iterate on Prompts**
   - Start with the master prompts provided
   - Refine based on results
   - Ask for specific improvements
   - Reference your Figma designs

5. **Test Early, Test Often**
   - Check performance on real devices
   - Test with actual content
   - Get user feedback
   - Iterate based on data

### Common Pitfalls to Avoid:

❌ Don't try to build everything at once
✅ Build and test one feature at a time

❌ Don't optimize prematurely
✅ Get it working first, then optimize

❌ Don't hardcode text
✅ Use i18n from the start

❌ Don't ignore mobile
✅ Design mobile-first

❌ Don't skip accessibility
✅ Build it in from day one

---

## 🚀 Quick Start Command

Once you're ready to begin, use this command to start your Next.js project:

```bash
npx create-next-app@latest ux-studio-website --typescript --tailwind --app --src-dir --import-alias "@/*"
cd ux-studio-website
npm install three @react-three/fiber @react-three/drei @react-spring/three framer-motion next-intl
```

Then copy **Prompt 1** into Claude.ai to generate your particle engine!

---

## 📚 Additional Resources

- **Three.js Documentation**: https://threejs.org/docs/
- **React Three Fiber**: https://docs.pmnd.rs/react-three-fiber/
- **Next.js App Router**: https://nextjs.org/docs/app
- **Framer Motion**: https://www.framer.com/motion/
- **next-intl**: https://next-intl-docs.vercel.app/
- **Sanity CMS**: https://www.sanity.io/docs
- **Vercel AI SDK**: https://sdk.vercel.ai/docs

---

## 🎯 Success Metrics

After launch, measure:

1. **User Engagement**
   - Average session duration (target: 2+ minutes)
   - Pages per session (target: 3+)
   - Bounce rate (target: <40%)

2. **Lead Generation**
   - Contact form submissions
   - AI assistant conversations completed
   - Newsletter signups
   - Consultation bookings

3. **Technical Performance**
   - Core Web Vitals scores
   - Uptime (target: 99.9%)
   - Error rate (target: <0.1%)

4. **SEO Performance**
   - Organic traffic growth
   - Keyword rankings
   - Backlinks acquired
   - Domain authority

---

## 🤝 Need Help?

When working with AI tools:

- Be specific about what you want
- Reference the design images you uploaded
- Ask for explanations if code is unclear
- Request TypeScript types for better DX
- Ask for tests and documentation
- Iterate on outputs until perfect

Remember: AI tools are your collaborators, not magic wands. You'll need to review, test, and refine the generated code.

---

**Good luck with your UX studio website! 🚀**

The particle metaphor is brilliant, and with the right implementation, this will be a stunning showcase of your design capabilities.
