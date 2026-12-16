# LearnBridge — Community Education & Empowerment Platform

LearnBridge is a responsive, multi-page frontend portfolio project for a fictional community education initiative. It illustrates how a nonprofit-inspired website can introduce educational program areas, encourage volunteering, and provide clear contact experiences without representing a real organization.

> **Demo notice:** LearnBridge is fictional. Impact figures are illustrative examples, not measured results. Volunteer and contact forms validate and display a local confirmation only; no information is transmitted or stored. No real address, phone number, or organization contact details are provided.

## Problem statement

Learners and communities can face barriers to welcoming, practical educational opportunities. This project presents a clear, approachable digital experience for communicating a community learning mission, explaining ways to get involved, and helping visitors explore example learning programs.

## Objectives

- Present a professional, accessible, mobile-first education initiative website.
- Communicate the fictional initiative's mission, vision, values, and objectives.
- Showcase four learning program concepts with interactive category filters.
- Demonstrate volunteer and contact form validation without collecting data.
- Provide clear navigation and a consistent experience across five connected pages.

## Technologies

- HTML5 and semantic page structure
- CSS3 with responsive layouts and reduced-motion support
- JavaScript ES6 for navigation, reveal effects, filters, and form validation
- Bootstrap 5.3 for responsive layout and navigation
- Font Awesome 6 for interface icons
- Google Fonts: Manrope and DM Sans

## Features

- Five distinct pages: Home, About, Programs, Volunteer, and Contact.
- Responsive navigation with active-page indication, mobile menu, skip link, and consistent footer.
- Mission and vision, values, objectives, learner-focused messaging, and clearly labelled illustrative figures.
- Four program cards with category filters and working links to the volunteer interest form.
- Client-side required-field, email, phone, and length validation.
- Clear success and error messages; forms do not send or save submissions.
- Scroll reveal animations, back-to-top control, and reduced-motion preference support.
- Royalty-free remote Unsplash image URLs with graceful image fallbacks.
- Unique page titles and descriptions, favicon, descriptive image alternatives, and semantic landmarks.

## Folder structure

```text
LearnBridge/
├── index.html
├── about.html
├── programs.html
├── volunteer.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   ├── programs.js
│   └── forms.js
├── assets/
│   └── images/
│       └── favicon.svg
└── README.md
```

## Installation and running

No build step or package installation is required.

1. Open the `LearnBridge` folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already available.
3. Right-click `index.html` and choose **Open with Live Server**.
4. Use the navigation to explore all pages.

Bootstrap, Font Awesome, Google Fonts, and the photography are loaded from external CDNs/URLs, so an internet connection is needed for those assets. The HTML, CSS, JavaScript, and favicon are local.

## Future enhancements

- Connect forms to a real, consent-based service with secure data handling and clear privacy terms.
- Replace illustrative program descriptions and figures with verified information from an actual organization.
- Add multilingual content and further accessibility testing with assistive technologies.
- Introduce locally hosted, optimized photography and a content management workflow.
