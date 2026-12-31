Modern Website Prompt & GitHub Reference GuideUse this guide when starting a new marketing site, product landing page, or portfolio—either by hand or with an AI coding agent.1. Kickoff Prompt for Modern WebsitesCopy and fill in the bracketed fields before running this in your editor or coding agent:Act as a Principal Frontend Engineer and Design Systems Director. Build a modern, responsive website for [BRAND / PRODUCT NAME] targeting [AUDIENCE], with the primary conversion goal of [SIGNUP / DEMO / PURCHASE].

Visual & Layout Direction:
- Aesthetic: [Editorial minimal / High-contrast dark / Crisp Swiss grid], avoiding generic purple-gradient AI clichés.
- Typography: Pair one expressive display font with a clean sans or monospace for metrics; use fluid clamp() sizing and tight tracking on headings.
- Color System: Define CSS custom properties / Tailwind v4 tokens for surface, elevated-surface, ink, muted-ink, accent, and border. Ensure WCAG AA contrast across light and dark modes.
- Structure: Sticky minimal nav, high-clarity hero with one primary CTA, asymmetrical or bento feature sections, real social proof, transparent pricing/FAQ, and a compact footer.

Motion & Polish:
- Use subtle, GPU-composited transitions (150-300ms ease-out) and respect prefers-reduced-motion.
- Include realistic hover, focus-visible, loading, and empty states.

Architecture & Quality:
- Stack: [Next.js / Astro / React + Vite + TypeScript + Tailwind CSS].
- Semantic HTML, keyboard-accessible interactive controls, responsive images with explicit dimensions (zero CLS), and clean modular components.

Deliver the folder structure first, then implement the design tokens, layout shell, and core sections.
2. GitHub Repositories to ConsiderTreat these as starting points and reference implementations rather than a permanent ranking:CategoryExample RepositoriesWhat to Look ForAI Design Prompts & Tokenslmatukas/web-style-atlas, tammo1007/ui-design-minimalRepeatable design directions, DESIGN.md rules, and agent promptsTailwind v4 & Component Blocksunoforge/unifyui-tailwind, Kakahaja07/fmuiModern utility patterns and copy-paste React/Next.js UI blocksMotion & Scroll Choreographyjaydickinson/free-gsap-effects, stwhello/gsap-coffeeScroll-triggered sections, hover states, and pacingMulti-Page & Portfolio Startersvamsi-venkatesh/portfolio-designs, wavival/wavival.devLayout rhythm, accessibility setups, and Canvas/WebGL accentsAgentic Site Workflowswebto-id/webto-studioMulti-step pipelines (Astro, Tailwind, GSAP, WebGL) for agentsVetting Checklist Before Adopting a RepoCheck the last commit date and open issues.Confirm React and Tailwind major-version compatibility.Verify prefers-reduced-motion support and keyboard navigation.Audit bundle weight before pulling in heavy GSAP, Three.js, or WebGL dependencies.3. Pre-Ship Audit ChecklistHierarchy: Can a visitor tell what the product does and what to click above the fold in 3 seconds?States: Are focus-visible rings, mobile menus, form validation, loading, error, and empty states styled?Performance: Are hero images compressed and sized with explicit dimensions to protect LCP and CLS?
