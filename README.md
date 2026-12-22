# CampeX-360 – 360° Virtual Campus Navigation & Club/Event Portal

## 🌐 Live Demo

**Explore the Virtual Campus:**  
https://campus360.kbtcoe.org/virtual_tour/index.html

**GitHub Repository:**  
https://github.com/vedantp2004/Campex-360

---

## 📌 Project Overview

CampeX-360 is a web-based virtual campus navigation platform designed to provide an immersive and interactive campus exploration experience.

The platform allows students, visitors, and faculty members to explore the college campus through 360° panoramic views, navigate between different campus locations, discover college clubs and events, and access campus-related information through an integrated chatbot.

It combines virtual reality, interactive maps, and modern web technologies to make campus exploration easier, more engaging, and accessible.

## ✨ Key Features

- **360° Virtual Campus Tour:** Explore different campus locations using immersive 360-degree panoramic images.
- **Virtual Campus Navigation:** Navigate between different buildings and campus locations.
- **Club & Event Portal:** Discover college clubs, activities, upcoming events, and announcements.
- **AI Chatbot:** Get assistance and answers to campus-related queries.
- **VR Mode:** Experience virtual campus exploration through VR technology.
- **Interactive Minimap:** View campus locations and navigate easily.
- **Google Maps Integration:** Locate campus buildings and access map-based navigation.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| 360° Virtual Tour | Marzipano |
| 3D Visualization & VR | Three.js |
| Styling | Tailwind CSS |
| Interactive Maps | Leaflet.js |
| Map Integration | Google Maps JavaScript API |
| Database / Backend Services | Project-configured services |

## 📂 Project Structure

```text
Campex-360/
│
├── client/
│   ├── public/
│   │   ├── images/
│   │   ├── virtual_tour/
│   │   ├── campus-hero.jpg
│   │   ├── college-bg.mp4
│   │   ├── college-bg.png
│   │   ├── index.html
│   │   ├── manifest.json
│   │   └── robots.txt
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── utils/
│   │   ├── App.css
│   │   ├── App.js
│   │   ├── App.test.js
│   │   ├── index.css
│   │   ├── index.js
│   │   ├── logo.svg
│   │   ├── reportWebVitals.js
│   │   └── setupTests.js
│   │
│   ├── .gitignore
│   ├── README.md
│   ├── package.json
│   └── package-lock.json
│
├── server/
│
├── .vscode/
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/vedantp2004/Campex-360.git
```

### 2. Navigate to the Project

```bash
cd Campex-360
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Start the Frontend

```bash
npm start
```

Open your browser and visit:

`http://localhost:3000`

### 5. Backend Setup

Open another terminal and navigate to the server directory:

```bash
cd server
npm install
```

Configure the required environment variables and start the backend using the script specified in the server's `package.json`.

*Note: Follow the server-specific README and configuration for the exact backend startup command.*

## 🔄 Application Workflow

1. Users access the CampeX-360 web application through a browser.
2. The React frontend displays the campus interface and available modules.
3. Marzipano loads panoramic images for 360° virtual campus exploration.
4. Users navigate between different campus locations.
5. Interactive maps help users identify important campus buildings.
6. The club and event portal provides information about college activities.
7. The chatbot assists users with campus-related queries.
8. VR functionality provides an immersive virtual exploration experience.

## 📦 Main Project Modules

| Module | Description |
|---|---|
| Virtual Campus Tour | 360° panoramic campus exploration |
| Campus Navigation | Navigation between campus locations |
| Club Portal | College clubs and student activities |
| Event Portal | Upcoming events and announcements |
| AI Chatbot | Campus-related query assistance |
| VR Experience | Virtual reality campus exploration |
| Interactive Map | Campus location visualization |

## 🚀 Future Enhancements

- Advanced AI-powered campus assistant.
- Real-time event notifications.
- Student login and personalized dashboards.
- Improved 3D campus visualization.
- Enhanced VR navigation experience.
- Mobile-friendly campus navigation.
- Live campus announcements and updates.

## 🎯 Project Objective

To develop an interactive virtual campus platform that simplifies campus exploration, improves accessibility to campus information, and connects students with college clubs and events using modern web and immersive technologies.

## 👨‍💻 Author

Developed as an academic project to demonstrate virtual campus navigation, 360° visualization, VR technology, and web-based campus management.

**Project:** CampeX-360  
**GitHub:** https://github.com/vedantp2004/Campex-360  
**Live Virtual Tour:** https://campus360.kbtcoe.org/virtual_tour/index.html
