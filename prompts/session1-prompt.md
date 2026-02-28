Create a simple bookstore landing page called "ByteBooks" with the following requirements:

1. HTML Structure:
   - Use semantic HTML5 tags (header, nav, main, section, footer)
   - Header with bookstore name "ByteBooks" and navigation menu with links for Home, Books, About, and Contact
   - Hero section with a welcome message "Welcome to ByteBooks" and tagline "Your Digital Library Awaits"
   - Featured books section with 3 book cards, each containing:
     * Book title (use: "The JavaScript Way", "Clean Code", "Design Patterns")
     * Author name (use: "Baptiste Pesquet", "Robert C. Martin", "Gang of Four")
     * Price (use: "$29.99", "$44.95", "$54.99")
     * A colored placeholder div for the book cover (different background color for each)
   - Footer with copyright text "© 2024 ByteBooks. All rights reserved."

2. CSS Styling (create external styles.css file):
   - Use this color scheme:
     * Primary color: #2563eb (blue)
     * Secondary color: #7c3aed (purple)
     * Background: #f8fafc (light gray)
     * Text: #1e293b (dark gray)
   - Style the navigation menu as a horizontal bar with the bookstore name on the left and menu items on the right
   - Use Flexbox to layout the 3 book cards side-by-side in a responsive grid
   - Add hover effects on book cards: scale to 1.05 and add a box shadow
   - Use clean, readable typography: system font stack with sans-serif fallback
   - Book cards should have white background, rounded corners, padding, and subtle shadows
   - Add appropriate spacing, padding (1-2rem units), and margins throughout
   - Hero section should have a light background and centered text

3. JavaScript Interactivity:
   - Add a button in the hero section labeled "Toggle Theme"
   - Write JavaScript code to toggle between light and dark mode when the button is clicked
   - Light mode: use the colors specified above
   - Dark mode:
     * Background: #0f172a (very dark blue)
     * Text: #f1f5f9 (light gray)
     * Card background: #1e293b (dark gray)
   - Apply the theme change to the entire page by toggling a class on the body element
   - Include smooth transitions for color changes (0.3s transition)

Create the complete project structure with index.html and styles.css files. Include clear comments in the HTML explaining the semantic structure, comments in CSS explaining the layout approach, and comments in JavaScript explaining the theme toggle logic. The page should work immediately when opening index.html in any modern browser.