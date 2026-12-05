# Calif Specialist Hospital — Pre-Hosting Checklist

Complete these tasks before deploying to Netlify.

---

## Content to Fill In

- [ ] **Fellowships & Memberships** — In the About section of `index.html`, replace the 5 "Fellowship placeholder" list items with Dr. Onwube's actual fellowships. You can add more `<li>` items as needed.

- [ ] **Testimonials** — Replace the 4 "Patient Name" and placeholder quotes with real patient testimonials.

- [ ] **3 New Nurses** — Replace "Nurse Name", placeholder photos (`team-image1/2/3.jpg`), and phone numbers (`0XXX-XXX-XXXX`) with real info.

- [ ] **Gallery Images** — Replace the 6 placeholder images with real photos of the hospital facility. Keep each image under 500KB for fast loading.

- [ ] **Team Phone Numbers** — Some team members still show `0XXX-XXX-XXXX`. Fill in real numbers.

---

## Testing

- [ ] Open the site on your **phone** and check all sections look good
- [ ] Click all **navigation links** (Home, About, Team, etc.) and make sure they scroll to the right section
- [ ] Click the **WhatsApp button** (green circle, bottom-right) and verify it opens WhatsApp
- [ ] Click a **gallery image** and verify the lightbox opens (full-screen image view)
- [ ] Click each **FAQ question** and verify the answer expands/collapses
- [ ] Click the **footer email** and verify it opens your email app
- [ ] Submit a test **appointment form** and check you receive it

---

## Deploying to Netlify

1. Go to https://app.netlify.com and log in
2. Click on your Calif Hospital site
3. Go to the **"Deploys"** tab
4. Drag and drop the `calif hospital` folder into the upload area
5. Wait ~10 seconds — done! Site updated with zero downtime.

---

## Files That Were Changed

- `index.html` — All new sections, updated email, nav, footer
- `css/tooplate-style.css` — All new styles, bug fixes
- `js/custom.js` — Carousels, FAQ toggle, gallery lightbox
