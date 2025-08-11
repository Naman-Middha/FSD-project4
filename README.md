**#FSD-project4**

Build an interactive 3D flip card using only HTML and CSS, where the card rotates
180° on hover to reveal additional content on the back. This project emphasizes the
use of transform (for rotation and 3D space) and transition (for smooth animation).


Requirements
1. Card Structure (HTML)
 Use semantic HTML (&lt;article&gt;, &lt;div&gt;, &lt;h3&gt;, &lt;p&gt;, &lt;img&gt;, etc.).
 Each card must have:
 A front face (e.g., image, title, short tagline).
 A back face (e.g., description, skills, or call-to-action button).
 Use a container that enables the flip effect.
2. 3D Flip Effect (CSS)
 On hover, the card must flip horizontally (around the Y-axis) to show the back.
 Use the following CSS properties:
 transform: rotateY(180deg) to flip the card.
 transition to animate the flip smoothly (duration: 0.6s, easing: ease).
 transform-style: preserve-3d to maintain 3D space.
 perspective to create depth.
 backface-visibility: hidden to hide the rear of each face.

3. Visual Design
 Front and back should be visually distinct (colors, layout).
 Use a clean, modern font (e.g., from Google Fonts like Poppins or
Montserrat).
 Add subtle shadows (box-shadow) and rounded corners (border-radius).
4. Image &amp; Content
 Include a placeholder or real image on the front.
 Back should contain a short description and a styled button (e.g., &quot;Learn
More&quot;).
Expected Behavior
 Default State: Only the front of the card is visible.
 On Hover: The card flips 180° to reveal the back.
 On Mouse Out: The card flips back to the front.
 The animation should be smooth and natural, not abrupt.
Deliverables
1. index.html – Well-structured, semantic HTML
2. style.css – Clean, commented CSS using only transform and transition
