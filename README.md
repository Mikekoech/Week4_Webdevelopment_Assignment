🌆 Discover Roret Town — Responsive Web Design Project
🧭 Overview

This project is a responsive webpage about Roret Town, a growing settlement in Kericho County, Kenya.
It was built to demonstrate the use of CSS Grid and Flexbox to create a modern, responsive, and visually structured layout — without using any external frameworks or libraries.

The page includes:

A header with navigation

A main content area describing Roret Town

A sidebar with quick facts

A footer

A card section (built with Flexbox) for visual highlights

🎯 Objectives

Practice and demonstrate CSS layout techniques (Flexbox + Grid).

Build a responsive webpage that adapts to desktop, tablet, and mobile screens.

Apply media queries effectively to control layout and visibility.

Write clean, maintainable HTML and CSS code following best practices.

🧩 Project Structure
roret-town/
│
├── index.html              # Main webpage file
└── styles/
    └── style.css           # CSS file with Grid, Flexbox, and Media Queries

🖥️ Features Demonstrated
🧱 1. CSS Grid Layout

Used to organize the main content area and sidebar:

.grid-container {
  display: grid;
  grid-template-columns: 3fr 1fr;
  gap: 20px;
}


➡️ This divides the page into a main area and a sidebar on large screens, and stacks them on mobile.

🧭 2. Flexbox Navigation & Cards

The navigation bar and content cards are built with Flexbox for easy alignment and responsiveness.

The cards automatically wrap and resize depending on screen width.

.card-section {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

📱 3. Responsive Design (Media Queries)

Media queries make the page mobile-friendly:

@media (max-width: 600px) {
  .grid-container {
    grid-template-columns: 1fr;
  }
  aside {
    order: -1;
  }
}


➡️ On smaller screens, the sidebar appears above the main content for better mobile flow.

🎨 4. Styling and Aesthetics

Soft color scheme inspired by Kericho’s green hills and tea plantations

Rounded edges and padding for better readability

Hover effects for interactivity

🌍 About Roret Town

Roret Town is a small but fast-growing urban center in Kericho County, surrounded by vast tea plantations, scenic highlands, and a peaceful rural environment.
The webpage highlights:

Roret’s tea industry

Natural beauty and cool climate

Growing local economy

⚙️ Technologies Used

HTML5 – Semantic structure and accessible layout

CSS3 – Grid, Flexbox, and media queries for responsiveness

No frameworks – 100% custom CSS

🚀 How to View the Project

Download or clone this folder:

roret-town/


Open the file index.html in your web browser.

Resize the window to test responsiveness on desktop, tablet, and mobile.

🧠 Key Learnings

Understanding how Grid and Flexbox can work together.

Structuring a webpage that remains readable and aesthetic on any screen size.

Writing clean, well-commented CSS code.

Building real-world responsive layouts from scratch.

👨‍💻 Author

Mike Cheruiyot Koech
Responsive Web Design Class — 2025
