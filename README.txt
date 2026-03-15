================================================================
  _   _ _______  ______  ___   _____ _____ 
 | \ | | ____\ \/ /  _ \/ _ \ / ____/ ____|
 |  \| |  _|  \  /| |_) | | | | (___| (___  
 | . ` | |___ /  \|  __/| |_| |\___ \\___ \ 
 |_|\_|_____/_/\_\_|    \___/ |____/|____/
                                             
        Smart Password Generator
================================================================

  Project   : NexPass - Smart Password Generator
  Version   : 1.0.0
  Author    : [Your Name]
  GitHub    : https://github.com/belkamed/NexPass
  

================================================================
  DESCRIPTION
================================================================

NexPass is a lightweight, client-side password generator built
with pure HTML, CSS and vanilla JavaScript. No frameworks, no
dependencies, no data sent anywhere. Everything runs locally
in your browser.

It supports multiple languages, security levels, a dark/light
theme with animated toggle, and custom background images.

================================================================
  FEATURES
================================================================

  - Generate secure passwords in one click
  - 3 security levels:
      * Easy   → 6 characters
      * Medium → 10 characters
      * Strong → 16 characters

  - 7 language character sets:
      * English   (Latin + special chars)
      * Français  (Latin + accented chars)
      * العربية   (Arabic script)
      * Русский   (Cyrillic script)
      * 中文       (Chinese characters)
      * Deutsch   (Latin + ÄÖÜß)
      * Español   (Latin + ñáéíóúü)

  - Mix mode: combine multiple languages into one password
  - RTL support for Arabic
  - UI language adapts automatically to selected language
  - Dark / Light theme toggle with animated sun/moon switch
  - Custom background images per theme
  - NexPass logo displayed top-left
  - Fully responsive (mobile friendly)
  - 100% client-side, no backend, no data collection

================================================================
  FILE STRUCTURE
================================================================

  NEXPASS GENERATOR/
  │
  ├── nexpass.html          ← Main application file
  ├── NexPass Logo.webp     ← Logo displayed top-left
  ├── backjung.jpg          ← Background image for dark mode
  ├── backclear.jpg         ← Background image for light mode
  └── README.txt            ← This file

================================================================
  HOW TO USE
================================================================

  Option 1 — Open locally:
  -------------------------
  Just double-click nexpass.html in your file explorer.
  It opens directly in your browser, no server needed.

  Option 2 — GitHub Pages (live link):
  -------------------------------------
  1. Push all files to a GitHub repository
  2. Go to Settings → Pages
  3. Set source to: main branch / root
  4. Save → your site will be live at:
     https://belkamed.github.io/NexPass/nexpass.html

================================================================
  HOW IT WORKS
================================================================

  The generator picks random characters from a character set
  built from the selected language(s). The length depends on
  the chosen security level. All randomness is handled by
  Math.random() — fully client-side, nothing is stored or sent.

  Theme switching adds/removes the "dark" and "light" CSS
  classes on the <body> element, swapping background images
  and color schemes instantly.

================================================================
  TECHNOLOGIES
================================================================

  - HTML5
  - CSS3 (transitions, flexbox, custom animations)
  - Vanilla JavaScript (no libraries)
  - No build tools required
  - No npm, no node, no frameworks

================================================================
  BROWSER SUPPORT
================================================================

  - Chrome / Edge    ✓
  - Firefox          ✓
  - Safari           ✓
  - Mobile browsers  ✓

================================================================
  LICENSE
================================================================

  MIT License — free to use, modify and distribute.
  Credit appreciated but not required.

================================================================
  CONTACT : 
   Discord User  : devaiq
  Youtube URL : https://www.youtube.com/@BELKANEX
================================================================

  GitHub  : https://github.com/belkamed

================================================================
