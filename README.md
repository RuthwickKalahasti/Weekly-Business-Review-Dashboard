# Weekly-Business-Review-Dashboard
A lightweight, interactive Weekly Business Review (WBR) dashboard that parses local CSV/Excel files to generate dynamic KPI cards, interactive slicers, and data visualizations using JavaScript, SheetJS, and Chart.js.

📊 Dynamic WBR Dashboard
A lightweight, fully client-side web application designed to transform raw Weekly Business Review (WBR) Excel and CSV data into a clean, interactive visual dashboard.

This project requires no backend server. It parses spreadsheet data entirely in the browser, ensuring data privacy and instant load times, making it a perfect tool for quick operational insights and reporting.

✨ Features
📁 Local File Parsing: Securely upload and parse .csv, .xls, and .xlsx files directly in the browser using SheetJS.
🎛️ Interactive Slicers (BI Features): Filter the entire dashboard dynamically by:
Week (Auto-detects active weeks)
Status (Completed, In Progress, etc.)
Completion Percentage (100% vs. Backlog)
📈 Dynamic Data Visualizations: Beautiful, responsive charts powered by Chart.js:
Bar Chart: Visualizes Processed vs. Backlog vs. SFH Backlog grids.
Pie Chart: Displays the split between Resolved and Pending records.
🧾 KPI Cards: Instantly calculates and displays critical metrics (Grids Processed, Total Pending UPIDs, Low Pending Grids, etc.) with color-coded UI elements.
📱 Responsive Design: A modern CSS layout utilizing CSS Grid and Flexbox to ensure the dashboard looks great on screens of all sizes.
📸 Screenshots
(Replace the links below with the actual paths to your screenshots once uploaded to GitHub)

Dashboard Overview Clean upload interface and dynamic KPI cards.

Charts View Responsive data visualization using Chart.js.

🛠️ Tech Stack
HTML5: Semantic structure.
CSS3: Custom variables, modern styling, hover effects, and responsive grid layouts.
Vanilla JavaScript (ES6+): Logic, DOM manipulation, and global state management for interactive filtering.
SheetJS (xlsx): For parsing Excel data into JSON arrays.
Chart.js: For rendering HTML5 Canvas charts.
🚀 Getting Started
Since this project runs entirely on the client side, installation is incredibly simple.

Prerequisites
A modern web browser (Chrome, Firefox, Edge, Safari).
A standard WBR Excel/CSV file to test the upload.
Installation & Usage
Clone the repository:
git clone [https://github.com/yourusername/wbr-dashboard.git](https://github.com/yourusername/wbr-dashboard.git)
Navigate to the project folder:

Bash cd wbr-dashboard Open index.html directly in your web browser. No local server (like Node.js or Python) is required!

Click Choose File, upload your WBR spreadsheet, and watch the dashboard generate instantly. Use the dropdown filters to slice the data.

📂 File Structure Plaintext 📁 wbr-dashboard ├── 📄 index.html # Main dashboard layout and UI components ├── 🎨 style.css # Styling, animations, and responsive rules └── ⚙️ script.js # Data parsing, filtering logic, and chart rendering 🤝 Contributing Contributions, issues, and feature requests are welcome! If you want to improve the parsing logic, add new chart types, or enhance the UI, feel free to fork the repository and submit a pull request.

📝 License This project is open-source and available under the MIT License.
