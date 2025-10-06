# Product & User Management System

A modern, responsive web application to manage products and users efficiently. This app features real-time data fetching, form validation, and a sleek, animated UI built with CSS variables, gradients, and smooth interactions.

## Features

- Add, view, and manage products with name, description, and price.
- Add, view, and manage users with username, email, and mobile number.
- Responsive and accessible design with ARIA attributes.
- Animated, neon-inspired UI using CSS variables and gradients.
- Client-side form validation with clear success and error feedback.
- Fetches data from API endpoints and updates UI dynamically.
- Supports CSRF protection for secure POST requests.

## Technologies Used

- HTML5 & CSS3 (with CSS Variables and animations)
- Vanilla JavaScript (Fetch API for backend communication)
- Responsive and accessible web design principles

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/ProdUserManager.git
Open index.html in your favorite browser.

Ensure your backend API is running and accessible at /api/products/ and /api/users/.

Interact with the app to manage products and users.

Project Structure
graphql
Copy code
/
├── index.html       # Main HTML file with embedded CSS and JS
├── README.md        # Project documentation
└── (optional files) # Add your backend and other assets as needed
API Endpoints Expected
GET /api/products/ - Fetch list of products

POST /api/products/ - Add a new product (expects JSON: { name, description, price })

GET /api/users/ - Fetch list of users

POST /api/users/ - Add a new user (expects JSON: { username, email, mobile_no }
