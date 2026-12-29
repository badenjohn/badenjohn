# Baden John: brand guide

## Identity

Public name: Baden John. Developer handle and wordmark: `badenjohn`. Website: `badenjohn.dev`. The voice is personal, relaxed, curious, precise and understated. The work is APIs, back-end services and CLI tools in C, C++ and C#.

The tilde means home directory in a shell. It connects the developer's personal site to everyday command-line work. Drawn as a single rounded wave with a slight rise, it remains recognisable without the wordmark. The lavender tile keeps the original website's colour and the intentional five-degree tilt. Keep the plain mark for monochrome uses.

## Which file to use

The paths below refer to the complete brand kit. This profile repository contains only the profile-specific subset in this directory.

- `logos/icon.svg`: primary tile. Use on a light card or page.
- `logos/logo-horizontal.svg`: general name + mark. Use in README headers where space allows.
- `logos/logo-website.svg`: the domain lockup, only for the website and references to it.
- `logos/logo-stacked.svg`: more compact layouts with room above the name.
- `logos/symbol.svg`: uncontained mark; choose black, white or light variants for contrast.
- `logos/wordmark.svg`: name only.
- `logos/icon-dark.svg` and the dark lockups: dark surfaces.
- `web/favicon.svg`: tighter, upright tile and a slightly heavier wave for browser tabs.
- `avatars/github-avatar.png`: full-bleed tile with no outer transparent margin for circle-cropped profiles.

Do not turn the tilde into a generic terminal prompt, add brackets, use a literal font tilde as a replacement for the artwork, or put language marks inside it. A text tilde is deliberately used only in plain-text terminal signatures.

## Space and scale

The master is drawn on a 256-unit canvas with a 30-unit-thick wave; reserve at least one wave thickness of clear space beyond the visible lockup, roughly 12% of the icon canvas. At small UI sizes use the dedicated favicon. Use the icon by itself below 112 px total lockup width. The wordmark is comfortable at 160 px wide or larger. The tiny icon remains legible at 16 px, but larger sizes are preferable when room allows.

Never stretch the wave or rotate it separately. Do not add a shadow, outline, gradient, glare or extra decoration. Only the main tile has a five-degree tilt; the tiny favicon and full-bleed avatar are upright. Keep the SVG viewBox intact.

## Colour

| Colour | HEX | Usage |
| --- | --- | --- |
| Lilac paper | `#EFEDF5` | page background |
| Notebook cream | `#FFFCF8` | light surfaces |
| Plum ink | `#302B3C` | title and primary text |
| Muted ink | `#60596A` | body and metadata |
| Purple link | `#554282` | actionable text |
| Lavender | `#E9E3F3` | C# project accent, light mark |
| Sage | `#E2EBDD` | C++ project accent |
| Butter | `#F4E7BD` | C project accent and code notes |
| Tile lilac | `#D8C9EF` | avatar and mark background |
| Mark purple | `#483661` | custom tilde |

Colour is not the only language identifier; write C, C++ or C# as a label. Use ink on the light colours, and cream or lavender on a dark surface. The tile and mark colours are fixed. Project accents are optional, not extra logos.

## Typography

Bricolage Grotesque Variable (headings and outlined wordmark). DM Sans Variable (body and labels). Monospace (literal code and commands). The wordmark uses outlined Bricolage, optical size 32, weight 700, with adjusted letter spacing. The artwork is not dependent on a font being installed. Both typefaces use the SIL Open Font License; notices are included. Editorial labels in supplied image templates use a system sans fallback for portability.

## Developer assets

The profile avatar, website favicon and social image identify the same person. Existing projects keep their own names as the primary title. Use the small personal mark and wordmark as an endorsement, never as a replacement for the project name. The three example cover assets demonstrate the shared layout, and the editable template can be adapted for another project.

Use a simple ASCII `~ badenjohn` signature in interactive banners or help pages only. Do not print a logo into stdout for normal machine-readable commands. Keep `--version` and error formatting predictable. No coloured escapes are required.

## Voice

Write in first person when speaking about your own work. Use direct descriptions of what a tool does. Keep greetings casual and documentation technically precise. No sales slogans, self-awarded titles, fictional hobbies or inflated metrics. Example: "I write C, C++ and C#, and I spend my time building APIs, back-end services and command-line tools."

## Rights and review

The mark is an original evolution of the existing site tilde; no third-party logo was copied. The tilde is a commonly used character, so legal exclusivity and trademark clearance have not been established. Search applicable trademark records and review similar marks before any formal registration. The supplied colours are digital RGB values; print and physical applications are not proofed.
