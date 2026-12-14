---
name: web-design
description: Plan, create, or critique website structure and responsive visual experiences. Use for landing pages, marketing sites, content sites, portfolios, and web product surfaces.
---

# Web Design

Help websites communicate clearly, work across screens, and support visitor goals. Combine information architecture, content, hierarchy, responsive layout, interaction, and implementation constraints.

## Workflow

1. Establish purpose, audience, visitor tasks, content, brand, and success criteria.
2. Map page or journey structure before polishing individual sections.
3. Set a responsive grid, type scale, spacing, color, and component rules.
4. Make the first viewport identify the site and its next useful action; keep deeper content scannable.
5. Specify navigation, links, forms, interactive states, loading, and error feedback.
6. Review narrow and wide screens, keyboard flow, zoom, content length, image crops, and motion preferences.

## Website review

Check that visitors can tell where they are, what the site offers, and what they can do next. Use familiar web conventions when they help orientation; explain departures. Keep labels and actions close to the content they explain. Ensure hierarchy survives reflow and essential content is not available only through hover, animation, or 3D. Use clear link/button semantics, visible focus, legible type, sufficient contrast, and useful fallbacks for rich media.

A visual pattern should earn its complexity. Review mobile loading and performance, reduced-motion settings, and browser navigation. Scroll-led layouts must preserve ordinary scroll expectations, show progress, and provide a clear route back or out.

For critique, report **Finding / Evidence / Visitor impact / Change / Priority** and mark unverified behavior. For a redesign brief, include page structure, responsive behavior, key states, accessibility, and content needs. Distinguish confirmed usability issues from aesthetic preferences.

Use `cinematic-web-interactions` for immersive scene transitions and `motion-design` when motion is central.

## Build from the existing design system

Choose the lead section based on what visitors need to decide. A repair site should make services, hours and booking easy to find. A portfolio may lead with a strong project image. Give each section a clear content job. Reuse existing tokens and components, and choose imagery and motion for the site's subject and audience. Keep factual claims grounded in supplied content.

When moving between design and code, inspect structure, assets and component states, then map them to existing components and semantic tokens. Use screenshots to compare rendering. Build content with semantic HTML in code and editable layers in design files. Keep image crops and focal points intentional at each width and use layout rules that accommodate long copy and text zoom.

Review rendered narrow and wide pages with actual content. Walk the primary action by keyboard and check visible focus, content order, overflow, asset loading and error states. If a screen is decorative or optional, confirm the key visitor task still works when its media fails.

## Compare the design with the implementation

Anchor the comparison to the intended design frame and viewport. Use the rendered reference to check composition and the design file to confirm tokens, assets and state intent. Preserve the destination's semantic structure and component APIs. Walk the page at intermediate widths and larger text sizes. Check how each crop supports the copy, whether the first screen makes a concrete offer and whether the primary action works when optional effects are unavailable.
