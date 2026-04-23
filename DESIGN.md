# Design System Documentation: Precision & Soul

## 1. Overview & Creative North Star: "The Neon Precisionist"
This design system is built for 'Brushing Barber Shop' in A Coruña—a brand that sits at the intersection of traditional craft and futuristic aesthetics. Our Creative North Star is **"The Neon Precisionist."** 

We are moving away from the "standard" barber shop aesthetic (wood, leather, vintage) toward a high-end, editorial digital experience that mirrors the sharp lines of a fresh fade and the sterile precision of professional tools. The interface must feel like a luxury watch or a high-performance vehicle: dark, sleek, and punctuated by high-energy accents. 

To break the "template" look, we utilize **intentional asymmetry**, where text-heavy editorial blocks are offset by large-scale typography and immersive, glass-layered cards. We don't just display information; we curate a digital space that feels as premium as the service itself.

---

## 2. Color & Atmospheric Theory
The palette is rooted in deep obsidian tones, providing a high-contrast canvas for our signature Lime accent.

### The Palette (Material Logic)
- **Primary (The Signature):** `#f3ffcc` (Lime-light) / `#c7fe00` (Main Lime).
- **Surface Hierarchy:** 
    - `surface`: `#0e0e0e` (The base floor).
    - `surface-container-low`: `#131313` (Structural sections).
    - `surface-container-highest`: `#262626` (Interactive cards/modals).
- **Alerts:** `error`: `#ff7351` (Use sparingly for cancellations or urgent errors).

### Visual Rules for Surfaces
*   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. We define space through **tonal transitions**. If a section ends, the background shifts from `surface` to `surface-container-low`.
*   **The "Glass & Gradient" Rule:** Floating elements (modals, dropdowns) must use a `backdrop-blur` of 12px-20px combined with a semi-transparent `surface-variant`.
*   **Signature Textures:** Apply a subtle radial gradient (e.g., `primary` to `primary-container` at 15% opacity) in the background of Hero sections to create "Digital Soul" and depth.

---

## 3. Typography: Editorial Authority
We pair the technical, geometric personality of **Space Grotesk** with the utilitarian clarity of **Inter**.

*   **Display & Headlines (Space Grotesk):** Use these for impact. The tight tracking and monospaced-adjacent feel of Space Grotesk suggest precision. **Display-lg (3.5rem)** should be used for hero statements, often with "Leading Zero" formatting (e.g., 01. Services) to lean into the technical aesthetic.
*   **Body & Titles (Inter):** Use Inter for all functional reading. **Body-md (0.875rem)** is your workhorse. Always maintain generous line-height (1.6) to ensure the dark theme remains legible and premium.
*   **Labeling:** **Label-sm (0.6875rem)** in uppercase with 0.1rem letter-spacing is reserved for metadata—like price points or barber expertise levels.

---

## 4. Elevation & Depth: Tonal Layering
In this system, depth is a result of light physics, not structural boxes.

*   **The Layering Principle:** Stacking follows a light-source logic. 
    - A `surface-container-lowest` card sits on a `surface-container-low` section. This "recessed" look feels more modern than a raised card.
*   **Ambient Shadows:** We avoid "black" shadows. Use the `on-surface` color (White) at 4% opacity with a 32px blur for floating elements. It should feel like a soft glow rather than a heavy weight.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke, use the `outline-variant` token at **12% opacity**. This creates a "precision wireframe" look without cluttering the visual field.
*   **Glow States:** Interactive elements (buttons, active chips) utilize a 10px outer glow using the `primary` color at 20% opacity to mimic neon tube lighting.

---

## 5. Components: The Precision Primitives

### Buttons: The "Call to Action"
- **Primary:** Solid `#c7fe00` (Lime) with `#4f6700` (Dark Olive) text. Border-radius: `full` (999px). 
- **Secondary (The Glass Button):** Transparent background, `backdrop-blur`, and a "Ghost Border" of Lime at 20%.
- **Haptic Feedback:** On hover, the button should "glow" rather than change color.

### Input Fields: The "Technical Entry"
- Forgo the four-sided box. Use a `surface-container-high` background with a bottom-only 2px stroke that activates to `primary` (Lime) on focus. Labels should be `label-md` and sit 8px above the field.

### Cards & Lists: Editorial Layouts
- **Cards:** Use `roundedness-lg` (1rem). No dividers. Separate content using `spacing-6` (1.3rem) of vertical white space.
- **Service List:** Use an asymmetrical layout. Price on the top-left, Service Name in `headline-sm` in the center, and "Book" as a text-only button on the right.

### The "Barber-Specific" Components
- **Time Slot Chips:** High-contrast `surface-container-highest` with `primary` text for available slots. Forbid the use of "X" or "Strikethroughs" for unavailable slots—simply dim them to 20% opacity.
- **Precision Slider:** For hair length or fade intensity selections, use a minimalist lime-colored line with no visible "handle" except for a glowing 4px vertical bar.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Negative Space:** If a screen feels crowded, increase your spacing to the next tier in the scale (e.g., move from `spacing-12` to `spacing-16`).
*   **Use Asymmetry:** Place images off-center. Let text overlap slightly with image containers using `z-index` layering and glass effects.
*   **Precision Details:** Use the `0.5` spacing (0.1rem) for microscopic details like icon-to-text distances.

### Don't:
*   **No Pure Black:** Never use `#000000` except for the absolute deepest background layers (`surface-container-lowest`).
*   **No Standard Dividers:** Never use a horizontal line to separate two items in a list. Use a background color shift or 24px of empty space.
*   **No Heavy Borders:** 100% opaque borders are the enemy of a premium feel. If you can see the border before you see the content, it’s too heavy.

### Accessibility Note:
While we lean into a "dark mode" aesthetic, always ensure that text in `on-surface-variant` (Grey) meets WCAG AA standards against the `surface` colors. Use the high-contrast Lime for critical actions to ensure they remain "pop" for users with visual impairments.