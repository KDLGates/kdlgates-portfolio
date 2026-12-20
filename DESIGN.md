# kdlgates.com design system

Deep teal and dark, never black. It's professional and plain, and the page opens on Kristopher's name, with "Systems Architect" beneath it. There are no gradients, glows or emoji.

Chosen on the "kdlgates.com directions" design canvas on December 17 and 18, 2026. On December 18 the coral palette was replaced with deep teal, and the side rail was changed so it never gets its own scrollbar. A copy of this system is saved in Claude as the Design System "kdlgates.com design system". When the two disagree, this file wins for the code.

## Tokens

Paste this `:root` block into the `<style>` of each page. Everything else refers to these names, which match the token names in the saved Claude design system.

```css
:root {
    /* Ground and surfaces */
    --ground: #12262A;        /* page background: deep blue-green, not black */
    --surface: #18323A;       /* side rail, cards, contact items */
    --line: #28474E;          /* 1px rules, card borders, past timeline nodes */
    --line-strong: #3A5F66;   /* secondary button border, tooltip border */

    /* Text */
    --ink: #E6F0EF;           /* headings, the name */
    --ink-body: #C3D3D2;      /* paragraphs */
    --ink-muted: #8FA8A8;     /* dates, inactive nav, captions */

    /* Teal */
    --teal: #1A7C77;          /* the darker teal: primary button fill */
    --teal-hover: #16706B;
    --on-teal: #F3FAF9;       /* text on a teal fill */
    --teal-bright: #5CC2B8;   /* teal as text and marks: title, monogram, status dot, current node, nav marker, focus ring */
    --link: #7FCFC6;          /* links and mono meta */
    --link-hover: #A6E0D9;
    --tag: #1F4F55;           /* tag fill, status dot ring */
    --on-tag: #D7EEEB;

    /* Type */
    --font-sans: 'Hanken Grotesk', system-ui, sans-serif;
    --font-mono: 'Spline Sans Mono', ui-monospace, monospace;

    /* Shape and space */
    --radius-md: 6px;
    --radius-full: 9999px;
    --rail-width: 360px;
    --touch-target: 44px;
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

`resume.html` keeps its own older variable names (`--bg`, `--accent`, `--accent-fill` and so on), set to the same values.

## Type scale

| Role | Font | Size / weight | Notes |
| --- | --- | --- | --- |
| Name (h1) | Hanken Grotesk | 46px / 700 | line-height 1.02, letter-spacing -0.03em; 40px below 900px |
| Title under name | Hanken Grotesk | 20px / 500 | `--teal-bright` |
| Section heading (h2) | Hanken Grotesk | 28px / 700 | letter-spacing -0.015em |
| Item title (h3) | Hanken Grotesk | 20px / 600 | 18px for timeline roles and skill groups |
| Body | Hanken Grotesk | 16px / 400 | line-height 1.6, `--ink-body` |
| Small | Hanken Grotesk | 15px | nav, company names, buttons at 600 |
| Meta | Spline Sans Mono | 12px / 400 | dates, tags, project stacks, status line; never uppercase |

## Color rules

- Teal does the work alone. Use no other hue.
- `--teal` fills only the primary button, with `--on-teal` text (about 4.8:1). On hover it goes darker, to `--teal-hover`.
- `--teal-bright` is teal used as text and marks on the dark ground.
- Every text color meets 4.5:1 on `--ground` and `--surface`.
- No gradients, glows, drop shadows, background images or left-border accent cards.

## Layout: side rail

- On screens wider than 900px, a `--rail-width` (360px) column on the left uses `--surface` with a 1px `--line` right border. Top to bottom it holds: the KG monogram, the name, "Systems Architect", the one-line bio, the status line, the vertical nav, the two buttons, then GitHub and LinkedIn in mono.
- **The rail never gets its own scrollbar.** It's sticky (`top: 0; height: 100vh`) only when the window is at least 901px wide and 760px tall. In a shorter window it scrolls with the page. Keep the rail's content under about 740px tall so the sticky case still fits.
- The right column holds the sections in this order: Experience, What I've Built, Skills, Education, Contact. Padding is 64px at the top and sides, with a 1000px maximum width.
- Below 900px the rail becomes a normal top block, the nav goes into a row, and grids drop to one column.

## Components

- **Buttons:** at least 44px tall, 20px side padding, `--radius-md`, 15px / 600. Primary is `--teal` with `--on-teal` text. Secondary has a 1px `--line-strong` border and `--ink` text.
- **Nav:** stacked links, each with a 1px `--line` bottom rule and 8px vertical padding. On hover or keyboard focus a link turns `--ink` and gets a 3px inset `--teal-bright` left marker with 14px left padding. There's no JavaScript, so there's no scroll-tracked active state. Below 900px the links sit in a row with a `--teal-bright` underline on hover.
- **Project card:** `--surface` fill, 1px `--line` border, `--radius-md`. A mono meta line in `--link`, then the h3, body and tags.
- **Timeline:** a 2px `--line` rule with a round 10px node per entry. The current role's node is filled `--teal-bright`, and past nodes are outlined in `--line`. Each entry has a mono date, the role, the company and its paragraph.
- **Tag:** `--tag` fill, `--on-tag` text, mono 12px, `--radius-md`, 4px by 8px padding. Highlighted tags add a 1px inset `--teal-bright` ring.
- **Tooltip:** skill tags keep their explanations. The tooltip is `--ground` with a 1px `--line-strong` border, set in 13px Hanken Grotesk, and it shows on hover or keyboard focus.
- **Contact item:** a `--surface` card with a 1px `--line` border, a mono label in `--ink-muted` and the value in `--ink`. The border turns `--teal-bright` on hover.

## Signature: KG monogram and status dot

- **KG monogram:** a 48px square with a 2px `--teal-bright` border and `--radius-md` corners, with "KG" in Hanken Grotesk 700 at 19px in `--teal-bright`. It sits above the name in the rail, links home, and is the favicon (an inline SVG data URL in `index.html`). On the resume page it's the 40px home link in the top bar.
- **Status dot:** an 8px `--teal-bright` dot with a 4px `--tag` ring, followed by "Open to work · Tampa Bay, Florida" in mono 12px `--ink-body`. Keep it true: change or remove it when it stops being the case.
- These two, plus the round timeline nodes, are the only decorative marks. Coral bars over headings were tried and turned down.

## Copy rules

- The name comes first and is the h1. "Systems Architect" sits under it.
- Use only real copy. No invented taglines, terminal prompts or fake labels.
- The bio is one line: "Full-stack developer with a .NET background."
- No emoji anywhere, and no repeated eyebrow labels above headings.

## Motion

- Only color changes on hover and focus, at 150ms. No fade-up, pulse or lift.
- The focus ring is a 2px `--teal-bright` outline with a 2px offset.
- Under `prefers-reduced-motion`, transitions and smooth scrolling are off.

## Print

`resume.html` prints on white, and `Kristopher_Gates_Resume.pdf` is built from that print stylesheet with WeasyPrint. Print uses the same fonts with deep teal ink: `#12262A` for the name and headings, `--teal` (`#1A7C77`) for the title, section titles, company names and bullets, and `#2E4448` for body text, with `#C9DCDA` rules. The dark background is for screens only.
