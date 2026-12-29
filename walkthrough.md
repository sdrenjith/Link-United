# Cinematic Cargo Ship Hero — Walkthrough

## What Changed

Replaced the Three.js wireframe globe hero with a cinematic CSS/Canvas/SVG cargo ship scene, upgraded site typography, and added maritime design touches.

### Files Created
| File | Purpose |
|------|---------|
| `src/components/scene/StarField.tsx` | Canvas star field, 300 stars, 20% twinkle |
| `src/components/scene/WorldMapWatermark.tsx` | SVG world map at 3.5% opacity |
| `src/components/scene/OceanSurface.tsx` | Animated SVG ocean waves + reflection |
| `src/components/scene/HorizonGlow.tsx` | Gold radial gradient at horizon |
| `src/components/scene/CargoShip.tsx` | Detailed SVG cargo ship (hull, containers, bridge, crane, wake, nav lights) |
| `src/components/scene/SceneOverlay.tsx` | Grain overlay + vignette |
| `src/components/sections/WaveDivider.tsx` | SVG wave section dividers |
| `src/components/sections/Marquee.tsx` | Infinite scrolling text strip |
| `src/components/HeroSection.tsx` | Composed hero with layered scene |
| `src/components/ui/MagneticButton.tsx` | Cursor-following magnetic CTA buttons |

### Files Modified
| File | Changes |
|------|---------|
| `index.html` | Cinzel + Outfit + Cormorant Garamond fonts, updated title |
| `src/index.css` | Full design system, keyframes (drift, rock, wake, shimmer, marquee), gold theme |
| `src/App.tsx` | Wired HeroSection, WaveDividers, Marquee |
| `src/components/layout/Navbar.tsx` | Transparent → glass blur on scroll, logo refinement |

## Design System
- **Typography**: Cinzel (headings) + Outfit (body) + Cormorant Garamond (italic accents)
- **Palette**: Deep sea navy `#020D1A` → `#0A2E4A`, gold `#C9A84C`
- **Animations**: Ship drift (30s), rock (6s), wake pulse, star twinkle, ocean shimmer, marquee scroll

## Verification
- `tsc --noEmit` — zero errors
- All components compile and render
- Responsive hero scales on mobile
