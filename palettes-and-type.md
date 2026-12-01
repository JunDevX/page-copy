# Palettes and typography

Pick by subject, never by habit. Rotate: if your last result used a given pairing or palette, choose another.

## Fonts (free, load via Google Fonts or Fontshare)

### Display / headline
| Mood | Fonts |
|---|---|
| Editorial, warm, literary | Fraunces, Newsreader, Instrument Serif, Gloock, Young Serif |
| Sharp, modern, technical | Bricolage Grotesque, Familjen Grotesk, Schibsted Grotesk, Onest |
| Geometric, confident | Outfit (sparingly), Red Hat Display, Lexend Deca, Sora (sparingly) |
| Condensed, poster-like | Anton, Bebas Neue (sparingly), Big Shoulders Display, Barlow Condensed |
| Quirky, characterful | Syne, Unbounded, Rubik Mono One, Climate Crisis |
| Fontshare (excellent, less common) | Cabinet Grotesk, General Sans, Clash Display, Satoshi, Switzer |

### Body / UI
Hanken Grotesk, Figtree, Public Sans, Source Sans 3, IBM Plex Sans, Literata, Source Serif 4, Lora (as body only), Commissioner, Albert Sans.

### Mono (only if the content is genuinely code/data)
JetBrains Mono, IBM Plex Mono, Martian Mono, Geist Mono.

### Banned
Inter, Roboto, Arial, Helvetica, Open Sans, Lato, Montserrat, Poppins, Nunito, Space Grotesk, plain `system-ui` as the design face.

### Pairing recipes
- Fraunces (headlines, 600, tight tracking) + Hanken Grotesk (body)
- Instrument Serif (huge headline) + Figtree (body)
- Bricolage Grotesque (800) + Source Serif 4 (body)
- Cabinet Grotesk (800) + Public Sans (body)
- Anton (headline) + IBM Plex Sans (body) for bold, poster-like pages
- A single family (e.g. Schibsted Grotesk 400/600/800) is fine if weights and sizes contrast strongly

### Type scale starter
```css
:root{
  --step--1: clamp(.83rem, .8rem + .15vw, .9rem);
  --step-0:  clamp(1rem, .95rem + .25vw, 1.125rem);
  --step-1:  clamp(1.25rem, 1.1rem + .7vw, 1.6rem);
  --step-2:  clamp(1.6rem, 1.3rem + 1.4vw, 2.4rem);
  --step-3:  clamp(2.2rem, 1.6rem + 3vw, 4rem);
  --step-4:  clamp(3rem, 1.8rem + 6vw, 7rem);
}
h1,h2{ letter-spacing:-0.02em; line-height:1.02; text-wrap:balance; }
p{ max-width:68ch; text-wrap:pretty; }
```

## Palettes (none purple)

Each has: bg / surface / text / muted / accent. Use at most one accent plus one support color.

| Name | Mood / good for | bg | surface | text | muted | accent |
|---|---|---|---|---|---|---|
| Deep Teal & Brass | studios, hospitality, finance | `#0F2A2B` | `#16393A` | `#EAF1EC` | `#9DB5B0` | `#D9A441` |
| Chalk & Cobalt | tools, SaaS, docs | `#F3F5F2` | `#FFFFFF` | `#14181F` | `#5B6472` | `#1F5BFF` |
| Moss & Bone | outdoors, wellness, food | `#E9E6D8` | `#F5F2E6` | `#1E2A1F` | `#667061` | `#3E6B3A` |
| Ink & Signal Red | media, events, music | `#12100F` | `#1C1917` | `#F2EDE6` | `#A39A90` | `#E5372B` |
| Sand & Ocean | travel, real estate | `#F6EFE4` | `#FFFFFF` | `#102A3A` | `#5E7482` | `#0E7C86` |
| Graphite & Lime | dev tools, security | `#16181A` | `#1F2326` | `#E8ECEA` | `#8D9794` | `#B6F442` |
| Rose Clay | beauty, boutique, craft | `#F7E9E3` | `#FFF6F2` | `#3A1F1D` | `#8C6A66` | `#B3402F` |
| Midnight & Amber | gaming, nightlife | `#0B1426` | `#12203A` | `#EDF1F9` | `#8A98B3` | `#FFB000` |
| Paper & Pine | law, education, nonprofit | `#FAFAF6` | `#FFFFFF` | `#17261E` | `#56655C` | `#146C43` |
| Concrete & Orange | industrial, logistics, build | `#DADAD6` | `#ECECE8` | `#1A1A1A` | `#5E5E5A` | `#FF5A1F` |

Note: some palettes above are common "AI tells" (cream+terracotta, black+acid-green). Use them only when the subject truly fits, and break the pattern with unusual layout and type.

## Making colors feel designed
- Tint your neutrals toward the accent hue slightly instead of pure grey.
- Use accent for ONE job (primary action, or one data highlight), not everywhere.
- Dark backgrounds: text at about 92% lightness, not pure white; avoid pure `#000`.
- Check contrast of muted text on surface: at least 4.5:1.
- If you need a gradient, use two close analogous hues (not purple) and keep it subtle, or use grain/noise via SVG filter instead.

## Layout ideas that avoid the card-grid trap
- Giant type that crops off the edge, with a small supporting paragraph.
- Asymmetric two-column hero (60/40) with an overlapping element.
- Sticky left column with scrolling right content (specs, docs, case studies).
- Horizontal scroll strip for a gallery or timeline.
- A full-width table or list with rich rows instead of cards.
- Big pull-quote section as a rhythm break between dense sections.
- Bento grid with deliberately different cell sizes and one cell that breaks the grid.
