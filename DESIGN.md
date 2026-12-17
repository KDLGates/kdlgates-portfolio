# kdlgates.com design system

Warm and dark without going black. Coral leads, sea green and dark cyan support it, and there are no gradients, glows or emoji. The page opens on Kristopher's name, with "Systems Architect" beneath it.

Explored and chosen on the "kdlgates.com directions" design canvas, December 17, 2026.

## Tokens

Paste this `:root` block into the `<style>` of each page. Everything else refers to these names.

```css
:root {
    /* Ground and surfaces */
    --ground: #1F1C1A;        /* page background */
    --surface: #2A2623;       /* side rail, cards, header band */
    --line: #3D3732;          /* 1px rules and card borders */
    --line-strong: #574E47;   /* secondary button border */

    /* Text */
    --text: #EFE9E3;          /* headings, names, primary text */
    --text-body: #D4CCC4;     /* paragraphs */
    --text-muted: #ADA49B;    /* dates, nav, captions */

    /* Accents */
    --coral: #F08A6C;         /* primary: title under the name, primary button, active nav */
    --coral-hover: #F5A68E;
    --sea: #5FB49C;           /* links, mono meta, timeline, status dot */
    --sea-hover: #86CDB8;
    --cyan: #1F5F66;          /* tag fill */
    --cyan-text: #DDF1EC;     /* tag text */

    /* Type */
    --font-sans: 'Hanken Grotesk', system-ui, sans-serif;
    --font-mono: 'Spline Sans Mono', ui-monospace, monospace;

    /* Shape and space */
    --radius: 6px;
    --rail: 400px;            /* side rail width on wide screens */
    --space-1: 4px;  --space-2: 8px;  --space-3: 12px; --space-4: 16px;
    --space-5: 24px; --space-6: 32px; --space-7: 48px; --space-8: 64px;
}
```

Fonts load from Google Fonts:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@400;500;600;700&family=Spline+Sans+Mono:wght@400;500&display=swap" rel="stylesheet">
```

## Type scale

| Role | Font | Size / weight | Notes |
| --- | --- | --- | --- |
| Name (h1) | Hanken Grotesk | 56px / 700 | line-height 1, letter-spacing -0.03em |
| Title under name | Hanken Grotesk | 21px / 500 | `--coral` |
| Section heading (h2) | Hanken Grotesk | 30px / 700 | letter-spacing -0.015em |
| Item title (h3) | Hanken Grotesk | 21px / 600 | |
| Body | Hanken Grotesk | 16px / 400 | line-height 1.6, `--text-body` |
| Small | Hanken Grotesk | 14–15px | nav, company names |
| Meta | Spline Sans Mono | 12px / 400 | dates, tags, project stacks; never uppercase |

## Color rules

- Coral leads. Use it for the title under the name, the primary button, the active nav marker and the signature detail. Nothing else is coral.
- Sea green is for links, mono meta, the current role on the timeline and the status dot.
- Dark cyan only fills tags. Keep green and cyan small next to coral.
- Text on a coral button uses `--ground`.
- No gradients, glows, drop shadows or background images.

## Layout: side rail

- On wide screens, a `--rail` (400px) column on the left uses `--surface` with a 1px `--line` right border. It holds, top to bottom: the name, "Systems Architect", the one-line bio, the status line, vertical nav, the two buttons, then location and GitHub in mono.
- The rail stays fixed (`position: sticky; top: 0; height: 100vh`) while the right column scrolls.
- The right column holds the sections in this order: What I've Built, Experience, Skills, Education, Contact. Padding is 64px top and 72px sides.
- Below 900px the rail becomes a normal top block and the right column follows it. Nav becomes a horizontal row.

## Components

- **Buttons:** at least 44px tall, 20px side padding, `--radius`, 15px / 600. The primary button is `--coral` with `--ground` text (hover `--coral-hover`). The secondary button has a 1px `--line-strong` border and `--text` text.
- **Nav:** stacked links, each with a 1px `--line` bottom rule and 10px vertical padding. On hover or keyboard focus a link turns `--text` and gets a 3px inset coral left marker and 14px left padding. The site has no JavaScript, so there is no scroll-tracked active state. Below 900px the links sit in a row with a coral underline on hover.
- **Project card:** `--surface` fill, 1px `--line` border, `--radius`, 22px by 24px padding. Mono meta line in `--sea`, then h3, then body.
- **Timeline:** a 2px `--line` rule on the left with a round 10px node per entry. The current role's node is filled `--sea`; past nodes are outlined in `--line`. Each entry has a mono date, the role (18px / 600), the company (15px, `--text-body`) and its paragraph.
- **Tooltip:** skill tags keep their explanations. The tip is `--ground` with a 1px `--line-strong` border, 13px Hanken Grotesk, and shows on hover or keyboard focus.
- **Contact item:** `--surface` card with a 1px `--line` border; mono label in `--text-muted`, value in `--text`. Border turns `--sea` on hover.
- **Tag:** `--cyan` fill, `--cyan-text`, mono 12px, `--radius`, 4px by 8px padding.
- **Status line:** an 8px `--sea` dot with a 4px soft ring (`rgba(95,180,156,0.18)`), then mono 12px `--text-body`: "Open to work · Tampa Bay, Florida". Keep it true: change or remove it when that stops being the case.

## Signature: KG monogram and status dot

- **KG monogram:** a 56px square with a 2px `--coral` border and `--radius` corners, "KG" in Hanken Grotesk 700 at 22px in `--coral`. It sits above the name in the rail, links home, and is the favicon (an inline SVG data URL in `index.html`). On the resume page it is the 40px home link in the top bar.
- **Status dot:** described under Components. It is the one place a dot appears in the rail; the experience timeline repeats the shape with round nodes (current role filled `--sea`, past roles outlined in `--line`).
- These two are the only decorative marks. Coral bars over headings were considered and turned down.

## Copy rules

- The name comes first and is the h1. "Systems Architect" sits under it in coral.
- Use only real copy. No invented taglines, no terminal prompts or fake labels.
- The bio is one line: "Full-stack developer with a .NET background."
- No emoji anywhere, and no repeated eyebrow labels above headings.

## Motion

- None beyond color changes on hover and focus (150ms). No fade-up, pulse or lift.
- Focus rings: 2px `--sea` outline with a 2px offset.
