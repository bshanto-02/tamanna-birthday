# **Tumu’s Diary 💗**

An interactive, mobile-first digital diary and birthday keepsake web application designed with realistic 3D book physics, handwritten typography, and encrypted content protection.

* **Live Demo:** <https://bshanto-02.github.io/tamanna-birthday/>

## **✨ Features**

* **3D Interactive Book Cover:** Features a realistic 3D perspective cover (`perspective: 1400px`) with gold foil styling, dashed borders, and a smooth opening animation (`rotateY(-168deg)`).

* **Birthdate Lock Screen:** Protects the diary entries behind a numeric passcode input (`D-M-YYYY` format) with a tactile shake animation on incorrect attempts.

* **Client-Side Encrypted Payload:** Stores diary content safely in an encrypted Base64 payload block (`<script type="text/plain" id="d">`) ready to be decrypted upon unlocking.

* **Realistic Paper & Page Turning:**

  * Lined notebook paper aesthetic with a pink margin line and top bookmark ribbon.

  * Smooth 3D page-turn transitions supporting both forward and backward navigation.

  * Touch-friendly swipe gestures (`touch-action: pan-y`) alongside button navigation and a quick-jump page menu.

* **Handwritten & Multilingual Typography:** Uses Google Fonts (`Caveat`, `Kalam`, and `Atma`) to blend casual English handwriting with expressive Bengali script support.

* **Scrapbook & Media Support:**

  * Polaroid-style photo frames with translucent washi tape accents, subtle tilts, and a full-screen lightbox zoom view.

  * Built-in toggle for background music (`🎵`) and ambient twinkling star particles.

* **Adaptive Dark Mode:** Automatically respects system color preferences (`prefers-color-scheme: dark`) and supports manual `[data-theme]` overrides, shifting from warm cream paper to a deep twilight palette.

* **Mobile Viewport Optimization:** Fully supports `env(safe-area-inset-*)` to ensure clean rendering around mobile notches and home indicators.

## **🛠️ Tech Stack**

* **HTML5:** Semantic structure with viewport-fit configurations for mobile devices.

* **CSS3:** Custom properties (CSS variables), 3D transforms, keyframe animations (`ink` text reveal, page flips, twinkling background), and layout styling.

* **Vanilla JavaScript:** Handles passcode validation, payload decryption, canvas effects, audio playback, swipe/menu navigation, and lightbox viewing.

## **🚀 Getting Started**

1. **Visit Live Site:** Open <https://bshanto-02.github.io/tamanna-birthday/> in a mobile or desktop browser.

2. **Local Setup (Optional):** Save the complete HTML file as `index.html` and open it in any modern web browser.

3. **Unlock:** Enter the configured birthdate in `D-M-YYYY` format on the cover screen and tap ✨ to open the diary.
