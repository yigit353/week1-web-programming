TExtend the existing ByteBooks bookstore landing page (index.html and styles.css from Session 1) with dynamic functionality. Keep all existing features (theme toggle, original 3 book cards) intact.

Add the following features:

1. Add a "Submit a Book" Form Section:
   - Create a new section below the featured books section with heading "Add Your Book"
   - Form should include these fields:
     * Book Title (text input, required, placeholder "Enter book title")
     * Author (text input, required, placeholder "Enter author name")
     * Price (number input, required, min="0", step="0.01", placeholder "0.00")
     * Genre (select dropdown with options: Fiction, Non-Fiction, Sci-Fi, Mystery, Romance)
   - Submit button labeled "Add Book"
   - Style the form to match the existing design: white card background, rounded corners, proper spacing
   - Form inputs should have borders, padding, and focus states that match the theme

2. JavaScript Form Handling:
   - Prevent default form submission behavior (no page reload)
   - Read all form input values when the form is submitted
   - Validate that all required fields are filled: if any field is empty, show an alert saying "Please fill in all fields" and stop processing
   - If validation passes:
     * Create a new book card element dynamically using DOM manipulation (createElement, classList, textContent)
     * The new card should match the styling of the existing book cards
     * Include a colored placeholder div for the book cover (use random background color from a predefined palette)
     * Add the new card to the featured books section
     * Clear all form fields after successful submission
     * Add a fade-in CSS animation to the new card (use CSS @keyframes fadeIn with opacity 0 to 1 over 0.5s)

3. Additional Interactivity - Remove Functionality:
   - Add a "Remove" button to ALL book cards, including the original 3 cards
   - Style the remove button as a small button in the top-right corner of each card (red background, white text)
   - When "Remove" is clicked:
     * Add a fade-out CSS class to the card (opacity 1 to 0 over 0.3s)
     * After animation completes (use setTimeout 300ms), remove the card element from the DOM
     * Update the book counter

4. Display a Live Book Counter:
   - Add a heading above the featured books section displaying "Total Books: X" where X is the number of books currently on the page
   - Update this counter automatically:
     * When a new book is added via the form (increment)
     * When a book is removed via the Remove button (decrement)
   - Style the counter to stand out (larger font, bold, use primary color)

5. Code Comments and Documentation:
   - Add detailed comments in the JavaScript code explaining:
     * How preventDefault() works and why we need it
     * The DOM manipulation process (createElement, appendChild, etc.)
     * Event delegation concepts
     * Why this manual approach is tedious and error-prone
     * How this sets up the need for frameworks like React that automate DOM updates
   - Include a comment block at the top of the JavaScript explaining: "This demonstrates manual DOM manipulation - the foundation of what React and Vue automate. Notice how we have to manually create elements, set properties, handle events, and update the counter. Frameworks handle this declaratively."

Ensure the theme toggle from Session 1 continues to work with the new elements (form inputs and dynamically added cards should respect the current theme). The page should remain fully functional when opened directly in a browser with no build step required.