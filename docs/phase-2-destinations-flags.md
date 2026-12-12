# Phase 2: Top Study & Global Destinations (Pixel-Perfect Match)

## Summary of Implementation
In 100% strict adherence to the client's close-up reference screenshots and zero-raw-code guidelines:
1. **100% Native Elementor Architecture:**
   - Zero raw HTML/CSS/JS widgets (`widgetType: html` count: 0).
   - Built exclusively with native Elementor Flexbox Containers (`elType: "container"`), native Heading widgets (`widgetType: "heading"`), and native Text-Editor widgets (`widgetType: "text-editor"`).
2. **Exact Typography & Header Styling (Screenshot 3 Match):**
   - **Eyebrow Pill Badge:**
     - Text: `EU HUBS & GLOBAL DESTINATIONS`
     - Typography: `Inter`, 11px, font-weight 800, uppercase, letter-spacing 1.2px, color `#00D2DF`.
     - Container: Padding `5px 18px`, border `1px solid #00B4C6`, border-radius `50px`, background `rgba(6, 26, 42, 0.85)`.
     - Spacing: `margin-bottom: 14px`.
   - **Main Title:**
     - Text: `Top European Study & Business Destinations`
     - Typography: `Inter`, 40px (tablet 30px, mobile 24px), font-weight 800 (Extra Bold grotesque), letter-spacing `-0.8px` (tight), line-height `1.2em`, color `#FFFFFF`.
     - Spacing: `margin-bottom: 14px`.
   - **Description Subtitle:**
     - Text: `Infisync Global provides end-to-end student consultation, university admissions, visa guidance, and reliable business setup across top European nations.`
     - Typography: `Inter`, 15px, line-height 1.55, color `#94A3B8`.
     - Layout: Centered with max-width `630px` (ensuring line 1 breaks precisely at `and` as in the reference screenshot).
3. **Card Architecture & Compact Action Button (Refined Match):**
   - **Outer Container:** `#08101E` dark navy background, `1px solid rgba(0, 180, 200, 0.32)` border, `20px` border-radius, `0 10px 26px rgba(0,0,0,0.5)` drop shadow.
   - **Top Portion (Image):**
     - Landmark photo with linear gradient overlay: `rgba(8, 16, 30, 0)` at 45% to `#08101E` at 100% with `background_overlay_opacity: 1.0` (eliminating any seam between the image and content bar).
     - Top-right badges (Compact Fixed-Width Pills, `--flex-grow: 0`, `--flex-shrink: 0`):
       - **Malaysia:** Solid cyan pill `#00B4C6` with white bold text `Asia Strategic Hub` (width `140px`).
       - **Lithuania:** `LT Office Hub` pill (width `115px`).
       - **Sweden:** `Global HQ (Stockholm)` pill (width `165px`).
       - **UK:** `UK Global Career Hub` pill (width `165px`).
       - **Italy:** `Historic & Cultural Hub` pill (width `165px`).
       - **Germany, Estonia, Czech Republic:** Clean without top badges (matching reference screenshot).
   - **Bottom Portion (Content):**
     - Solid `#08101E` background.
     - Country Name: `Inter`, font-weight 800, 19px, letter-spacing `-0.4px`, `#FFFFFF`.
     - Tags: `Inter`, font-size 12px, font-weight 500.
       - **Malaysia:** Highlighted in vibrant cyan `#00D2DF` (`SE Asia Gateway • UK Curriculum Campuses`).
       - **Other destinations:** `#94A3B8` slate gray (`Study • Business • Work • PR`, etc.).
     - **Compact Action Squircle Button (Fixed 36px x 36px, NO Stretch):**
       - Constrained via `content_width: "full"`, `width: 36px`, `min_height: 36px`, `_flex_size: "none"`, `_flex_align_self: "center"` (generates `--width: 36px; --flex-grow: 0; --flex-shrink: 0; --align-self: center;`).
       - Squircle shape with `border-radius: 10px`.
       - Background: `#083244` dark teal, `1px solid rgba(0, 210, 223, 0.45)`.
       - **Arrow:** Elementor native `icon` widget (`fas fa-arrow-right`, 13px, color `#00D2DF`), centered and crisp, matching reference close-up.
4. **Resolution of Stretched Background Boxes:**
   - **Eyebrow Badge:** Fixed `--width: 255px; --align-self: center; --flex-grow: 0; --flex-shrink: 0;`. Removed `margin: auto` which caused invalid `autopx` in Elementor CSS. Now tightly hugs content and sits centered above the main title.
   - **Card Action Buttons:** Replaced unconstrained flex container with fixed 36px squircle container (`_flex_size: "none"`), eliminating the wide stretched pill shape.
   - **Destination Badges:** Constrained all landmark badges with explicit width and `_flex_size: "none"` so they remain compact pills in the top-right corner.
   - **Clean Elementor Tree:** Completely purged legacy hidden raw HTML widgets (`eccad16`, `6d352e0`, `7067ced`) from section elements.
5. **Responsive Grid & Centered Alignment:**
   - 3-column landscape grid (`width: 31.8%`, `gap: 24px 28px`), centered alignment (`justify-content: center`).
   - Tablet: 2 columns (`width: 48%`).
   - Mobile: 1 column (`width: 100%`).
   - Standardized `1240px` boxed section container width.
