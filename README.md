# Framer Playground

A sandbox of small animated UI experiments, built while learning [Framer Motion](https://motion.dev). Each experiment is its own page, reachable from the sidebar.

Most of these follow tutorials (credited below) and then go a bit further. The code comments explain why things work the way they do, so the repo doubles as my notes.

## Experiments

| Page | What it shows |
| --- | --- |
| Panel Resize | A panel that animates its height to fit new content, using `useMeasure`, with old content sliding out before new content slides in |
| Step Wizard | A multistep progress indicator. Steps animate between inactive, active and complete with variants, and the check mark draws itself with `pathLength` |
| Messages | A chat thread where messages are added and removed at random spots, and the rest reflow with `layout` animations and a stagger |
| Dock Widget | A macOS-style dock where icons grow as the cursor gets closer, using motion values and springs so mouse movement doesn't re-render React |
| Gradient Hover | Cards with a radial glow that follows the cursor, built with `useMotionValue` and `useMotionTemplate` |
| Dropdown | A Radix dropdown menu with enter and exit animations, taking control of its open state so the menu can finish closing before an action runs |
| Slide Sidebar | A sidebar that slides open with staggered links and a rotating toggle button |
| Clipboard Copy | A copy button whose icon draws into a check mark, with opacity tied to the path length via `useTransform` |
| Shapes | A grab bag of variants, staggered children, hover effects and repeat types (`loop`, `mirror`, `reverse`) |
| Carousel | A word carousel that slides in the direction you click, using `AnimatePresence` with custom direction and width |
| Line Chart | A D3 line chart whose line and points animate in on load |

## Built with

React 18, Vite, Framer Motion 10, Tailwind CSS, Radix UI, D3 and date-fns.

## Running it

```bash
npm install
npm run dev
```

## Credits

- Panel Resize, Step Wizard, Messages and Dock Widget: Sam Selikoff ([Build UI](https://buildui.com) and his YouTube channel)
- Carousel: [this video](https://www.youtube.com/watch?v=aV2YJuxQ2vo)
- Slide Sidebar: Will Johnson, [egghead](https://egghead.io/blog/how-to-create-a-sliding-sidebar-menu-with-framer-motion)
