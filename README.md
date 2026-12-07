🛡️ BdrPanel — Modern Sign Up, Login & User Dashboard

BdrPanel is a professional Sign Up, Login, and User Dashboard application built with a single-file (index.html) architecture, combining modern UI design with client-side security practices.

✨ Key Features

Modern Split-Screen Design: Features a brand showcase with animated mesh/glow background effects and a fully responsive form interface.

Smart Authentication Flow: Smooth tab switching between Sign Up and Login, real-time field validation, and user-friendly inline error & toast notifications.

Live Password Strength Meter: Real-time visual indicator checking password length, uppercase letters, and numeric requirements.

Cryptographic Security (SHA-256): Uses the Web Crypto API to hash passwords with SHA-256 instead of handling plain text.

Session Management: Includes "Remember Me" support and a secure logout flow.

User Dashboard: Dynamic initials avatar, account & security summary cards, and live profile editing (Full Name, Title, Phone).

Zero-Build Setup: Runs directly in the browser without any package manager or build step.

🛠️ Tech Stack

HTML5 — Semantic and accessible page structure

Tailwind CSS (CDN) & CSS3 — Modern design system, custom animations, and full mobile responsiveness

Vanilla JavaScript (ES6+) — Modular application logic, DOM management, and form validation

Web Crypto API — In-browser SHA-256 password hashing

🚀 Getting Started

No local server or build tools are required to run this project:

Clone the repository:

git clone https://github.com/<your-username>/bdrpanel.git


Navigate to the project directory:

cd bdrpanel


Open index.html directly in your browser.

🌐 Deploying with GitHub Pages

Go to Settings > Pages in your GitHub repository.

Select main (or master) as the Branch and / (root) as the folder, then click Save.

Your live BdrPanel demo will be available in a few moments.

📁 Project Structure

bdrpanel/
├── index.html      # Main single-file application (HTML, CSS, JS)
├── README.md       # Project documentation
└── LICENSE         # MIT License


⚠️ Security Note

This project is a frontend authentication and user dashboard prototype. For production environments, authentication and data persistence should always be backed by a secure server (backend) and database infrastructure.

📄 License

This project is licensed under the MIT License.
