# Design Tokens

**Status:** Draft; finalize in Figma before implementation.

## Token categories

- Color: background, surface, elevated surface, text, muted text, border, primary action, focus ring, success, warning, danger, info.
- Typography: display, heading, body, label, metadata; limit font families and weights.
- Spacing: consistent scale.
- Radius: small, medium, large, pill.
- Elevation: restrained shadows for hierarchy.
- Layout: content max width, sidebar width, table density, responsive breakpoints.
- Motion: duration and easing tokens.

## Direction

A trustworthy industrial SaaS visual language: clear, precise, calm, operational. Avoid defaulting to generic purple gradients or excessive glassmorphism. Select palette only after testing real dashboard, form, table and 3D scenes in both light/dark modes.

## Requirements

- Centralize tokens in CSS variables/Tailwind theme.
- Semantic colors must be consistent.
- Maintain readable contrast.
- Define dark/light mode only if both can be maintained.
- Include focus-visible and high-contrast states.
