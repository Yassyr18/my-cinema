🎬 my-cinema

A lightweight, zero-dependency Progressive Web App (PWA) for discovering, browsing, and organizing movies and shows—built with pure web standards for speed, simplicity, and installability on any device.

✨ Features

• Zero-Framework Architecture: Built entirely with vanilla JavaScript (app.js), semantic HTML5 (index.html), and modern CSS3 (style.css)—no heavy runtime bloat.
• Installable PWA: Includes a full Web App Manifest (manifest.json) and custom vector icon (icon.svg) so you can install it directly to your desktop or mobile home screen.
• Fast & Lightweight: Optimized to load quickly and run smoothly even on low-spec hardware and slower network connections.
• Privacy-First: No mandatory accounts or invasive third-party tracking.

📁 Project Structure

Show Code
Download diagram SVG

🚀 Getting Started

Because my-cinema uses pure web standards with zero build steps, you can run it locally in seconds:
1. Clone the repository:bash
git clone https://github.com/Yassyr18/my-cinema.git
cd my-cinema
Use code with caution.
2. Start a local static server (required for PWA manifest features):bash
# Using Python
python -m http.server 8080

# Or using Node.js
npx serve .
Use code with caution.
3. Open in your browser:
Visit http://localhost:8080 and click your browser's Install App icon in the address bar to install it as a standalone app.

🗺️ Roadmap

• [ ] Service Worker caching for full offline browsing
• [ ] Persistent local watchlists and favorites
• [ ] Advanced genre, year, and rating filters
• [ ] Enhanced keyboard navigation and screen-reader accessibility
• [ ] Automated end-to-end UI tests

🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome!
1. Fork the repository
2. Create a feature branch (git checkout -b feature/your-feature)
3. Commit your changes (git commit -m "Add your feature")
4. Push to your branch (git push origin feature/your-feature)
5. Open a Pull Request

📄 License

This project is open source and available under the MIT License.
