# Maeesha Bliss: Hair, Skin & Makeup Studio

A modern, interactive static website for **Maeesha Bliss**, a calm beauty and bridal studio in Sylhet, Bangladesh. Originally built as an early beginner project, this redesign transforms it into a tactile, boutique web experience using pure **HTML, CSS, and vanilla JavaScript**—with zero frameworks or build tools.

🔗 **Live Site:** [https://cyber-mood.github.io/MAEESHA-BLISS/](https://cyber-mood.github.io/MAEESHA-BLISS/)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7f84769b-d894-4d76-a9be-4b4500027011" />


---

## Key Features

- **Plum & Noir Day/Night Mode:** Switches smoothly between *Plum & Champagne Gold* (Day) and *Velvet Noir & Rose Gold* (Night) using a circular View Transition ripple, saved via `localStorage`.
- **Live Studio Hours & Filterable Menu:** Displays real-time Open/Closed status for Sylhet studio hours and lets visitors filter services in Bangladeshi Taka (`৳`) with direct booking pre-selection.
- **Color Story & Bridal Lighting Lab:** Explore four curated makeup moods with clickable pigment swatches and a **2700K–6500K Kelvin slider** simulating *Candlelit Biye*, *Sunlight Nikah*, and *Camera Flash* lighting.
- **Bridal & Event Package Customizer:** Mix and match wedding looks plus bridesmaid count with automatic **10% / 15% bundle discounts** that carry straight into the booking form.
- **30-Day Bridal Prep Timeline:** Generates a personalized countdown schedule from any wedding date with persistent browser checkboxes and one-click date booking.
- **Metallic Gift Voucher Studio (PNG Export):** Customize recipient name, sender, note, Taka amount, and finish (*Plum Silk*, *Champagne Gold*, *Velvet Noir*) with interactive 3D foil tilt—and download a 300 DPI rounded-corner PNG card rendered via HTML5 Canvas.
- **Bridal Fabric Drape Studio:** Pair 5 woven saree/lehenga textiles (*Benarasi*, *Jamdani*, *Marigold*, *Emerald Velvet*, *Champagne Organza*) with 3 jewelry finishes to preview matching eye, lip, hair, and nail pairings.
- **Wax-Sealed Booking Pass & `.ics` Export:** Submitting an appointment reveals a Plum Silk envelope with a clickable **"MB"** wax seal that unfolds into a studio pass featuring a generated SVG QR code and a one-click `.ics` calendar file download.

---

## Tech Stack

- **Structure:** Semantic HTML5 + Inline SVG Favicon & OpenGraph Meta Tags
- **Styling:** Vanilla CSS3 (Custom Properties, Grid/Flexbox, View Transitions API, subtle SVG grain overlay)
- **Interactivity:** Vanilla ES6+ JavaScript (HTML5 Canvas PNG export, IntersectionObserver reveals, `localStorage`, `.ics` generator)
- **Typography & Icons:** Google Fonts (*Cormorant Garamond* & *Plus Jakarta Sans*) and Font Awesome 6

---

## 📁 Project Structure

```text
├── index.html   # Page sections, semantic markup, and modal/lightbox layouts
├── style.css    # Day/Night design tokens, responsive grids, and animations
└── script.js    # Interactive studios, calculators, canvas voucher, and booking pass
