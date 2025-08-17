# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the official website for Reiki Malaysia by Master Terry Ng, built with Astro web framework. The site promotes Reiki healing services, training programs, and provides contact information for booking consultations. All content must be based on factual information from `info.md` and the existing website - no hallucination is allowed.

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start development server (usually on localhost:4321) |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview production build locally |
| `npm install` | Install project dependencies |

## Tech Stack & Architecture

**Framework**: Astro 5.13.0 with static site generation
**Styling**: Tailwind CSS with custom design system
**Fonts**: Outfit (sans-serif) and Merriweather (serif) from Google Fonts
**Icons**: Lucide Icons via CDN
**Interactivity**: Alpine.js for mobile menu and smooth interactions
**Build**: Static site generation with no backend requirements

## Project Structure

```
src/
├── layouts/
│   └── Layout.astro          # Main layout with navigation and footer
└── pages/
    └── index.astro           # Single-page website content

public/                       # Static assets
tailwind.config.mjs          # Tailwind configuration
astro.config.mjs            # Astro configuration with Tailwind integration
info.md                     # Source content about Master Terry's services
```

## Design System

**Primary Color**: Emerald (`emerald-600` - #059669)
**Secondary Colors**: Slate grays for text and backgrounds
**Typography**: 
- Headings: Merriweather (serif)
- Body text: Outfit (sans-serif)
**Layout**: Single-page application with smooth scroll navigation

## Content Guidelines

**Source of Truth**: All website content must derive from `info.md` which contains accurate information about:
- Master Terry Ng's credentials and specializations
- Service offerings and pricing (RM 200 for therapy sessions, RM 400 for house calls, etc.)
- Training programs (Basic Level, Advance Level, Apprenticeship, Energy Reading)
- Contact information and location details
- Business hours and availability

**No Fabrication**: Never add services, credentials, or information not explicitly mentioned in the source material.

## Key Sections

The website contains these main sections accessible via navigation:
1. **Hero** - Introduction with call-to-action for consultations
2. **About Reiki** - Educational content about Reiki healing benefits
3. **Services** - 6 service cards with detailed pricing and features
4. **Training** - 4 training programs with course details
5. **Master Terry** - Credentials, leadership roles, and specializations
6. **Testimonials** - Client experiences (sample content)
7. **Contact** - Location, phone, availability, and booking CTAs

## Development Patterns

**Layout Component**: `Layout.astro` contains the complete page structure including:
- Fixed navigation with mobile responsive menu (Alpine.js)
- Main content slot
- Footer with contact information and social links
- All necessary CSS, fonts, and script imports

**Single Page Architecture**: All content is in `index.astro` as a long-scroll page with anchor navigation.

**Styling Approach**: 
- Tailwind classes for layout and components
- Custom CSS for animations and complex interactions
- Service cards use hover effects and consistent spacing
- Mobile-first responsive design

**Interactive Elements**:
- Alpine.js for mobile menu toggle
- Lucide icons throughout the interface
- Smooth scroll navigation between sections
- Fade-in animations on scroll using Intersection Observer

## Content Maintenance

When updating content:
1. Verify all information against `info.md`
2. Maintain consistent pricing format (RM amounts)
3. Preserve Master Terry's official credentials and roles
4. Keep contact information accurate (phone: 012-2222278, location in Ara Damansara)
5. Ensure all service descriptions match the source material

## Performance Considerations

- Static site generation provides optimal loading speed
- Fonts are preloaded for better performance
- Icons load from CDN but are initialized after page load
- Images should be optimized and placed in `public/` directory
- Tailwind purges unused CSS automatically

## Deployment

The site generates static files in `dist/` directory which can be deployed to any static hosting service without server requirements.