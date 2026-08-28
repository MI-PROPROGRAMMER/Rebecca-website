# SNR Solutions ByDesign® — site rebuild

Concept redesign for Rebecca Klaassen. Astro + hand-written CSS, static output.

## Run

    cd site
    npm install
    npm run dev      # http://localhost:4321

## Structure

    src/styles/global.css        design tokens (colour, type scale, rhythm)
    src/layouts/Base.astro       shell, fonts, scroll-reveal observer
    src/components/Nav.astro
    src/components/Footer.astro
    src/components/ContactBlock.astro
    src/components/MethodRing.astro   signature: scroll-linked 5-arc method ring
    src/pages/index.astro            home
    src/pages/about.astro            about
    src/pages/services.astro         all four services, anchor-linked
    src/pages/resource-centre.astro  watch & listen + The Fifth Element
    src/pages/contact.astro          contact
    src/pages/privacy.astro          holding page — needs real text
    src/pages/terms.astro            holding page — needs real text

## Design tokens

Palette is derived from the QuantumFusion® wheel, not invented:
plum (`--plum-900/800/700/500`), bronze (`--bronze`), Rebecca's bright
gold (`--gold`, accents only), warm bone (`--bone`).

Type: Newsreader (display) + Instrument Sans (body), both Google Fonts.

## Before this goes anywhere public

- Replace the Formspree placeholder in `ContactBlock.astro`
  (`action="https://formspree.io/f/REPLACE_ME"`) with a real form ID.
- `/privacy` and `/terms` are holding pages. Nothing was drafted on
  Rebecca's behalf — they need her real wording before the forms
  collect anything.
- Newsletter subscribe on `/resource-centre` uses the same Formspree
  placeholder and needs its own list/endpoint.
- The four LinkedIn Live module cards and the Fifth Element "Read more"
  have no destination URLs yet.
- Add `noindex` until Rebecca approves — this is an unofficial concept
  using her name, photos and trademarks.
