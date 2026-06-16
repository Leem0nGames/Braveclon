## 2025-05-15 - [Form Accessibility and Reusable Components]
**Learning:** Standard accessibility pattern for forms in this project requires linking `label` elements to `input` fields using `htmlFor` and `id` attributes. Using reusable UI components like `Button` ensures consistent UX patterns (like loading states) across the application.
**Action:** Always check if a reusable component exists before implementing custom buttons for core flows, and ensure form fields are properly labeled for screen readers.

## 2025-05-24 - [Global Alert System and Interaction Feedback]
**Learning:** Replacing native browser `alert()` with a themed, accessible notification system significantly improves visual consistency and allows for non-blocking user feedback. Differentiating between 'success' and 'error' variants provides immediate semantic clarity.
**Action:** Use the `triggerAlert` system for all transaction-like feedback. Ensure icons/emojis are hidden from screen readers using `aria-hidden="true"` and interactive elements have clear focus states.
