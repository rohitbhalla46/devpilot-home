# DECISIONS.md — DevPilot Home Page (Part 2)

## 1. Why this approach over the obvious alternative I rejected?

The obvious default for an "AI product" home page is the generic SaaS
template: hero with a big stat, testimonial carousel, feature icons in a
A three-column grid was rejected by me since the brief specifically imposes penalties for it.
looking templated and rewards showing the product, not claiming things
about it.

Instead I built the home page around DevPilot's actual product surface —
A code difference. The hero displays a live "before/after" diff animation (a
session bug getting fixed in real time), and the product-showcase section
reuses the same diff visual language instead of a generic dashboard
This is what leads to the "wow, I want an account" moment.
watching the product do the one thing it's for, in the first few seconds,
not from advertising copy.

I also left out the numbered feature markers (01/02/03) on the four-feature grid.
Those four capabilities (Understand / Fix / Refactor / Generate) aren't a
sequence a user moves through in order, so numbering them would have been
decoration pretending to be information — a pattern the challenge brief
It explicitly names using a generic default as a possibility to avoid.

## 2. One trade-off I made under the time limit, and what I'd do with a real week

**Trade-off:** All product interactions (the diff animations, the hover
reveals on the feature cards) are scripted/staged in the frontend — there's
There is no actual artificial intelligence or backend support for them; this is expressly permitted by the brief.
("a mock dashboard card, a demo interaction — your call"), but it means
the demo is a fixed sequence rather than something a visitor can actually
drive.

**With a real week**, I'd wire the hero's "paste your bug / paste a
snippet" interaction to a real (rate-limited, sandboxed) LLM call so a
visitor could try their own code and get a real diff back — turning the
A demo from 'watch it happen' to 'make it happen' and I'd also include a proper
design token system (CSS custom properties are already there, but I'd
extract a documented scale) and test the color-mix()-based theming across
older browsers, since color-mix() isn't universally supported yet and I'd
want a solid fallback.

## 3. Where I used AI tools, and what I personally verified or changed afterward

I used Claude to help create the HTML, CSS and JavaScript structure for the page. This included the layout, the diff-animation component, the theme toggle and the Konami-code easter egg. I based this on a page structure and product spec that I wrote myself.

What I personally checked and changed:

- I went through every line of text to make sure it does not have any numbers, testimonials or logos. The line that says "Python, TypeScript, Go, Rust, +12 more" and the line that says "built by one developer" are honest. Not made up to sound good.

- I tested the page on big screens like 390px and 1440px widths. I made some changes to the features grid and hero grid so they look good on screens. The first version of the page did not look right on screens.

- I checked to make sure the dark and light theme toggle changes every color, on the page not the background. The first version of the page missed some colors on the diff badges so I fixed them using the CSS custom-property system.

- I read through all the JavaScript code, which includes things like saving the theme and the Konami sequence and making things appear when you scroll to them. I understand what each part of the code does and why it is there because I will need to explain it.