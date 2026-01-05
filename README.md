# Mappls Advanced Map Application 🗺️

An interactive web mapping application built with Mappls (MapmyIndia) API, featuring real-time geolocation, route planning, POI search, weather overlays, and custom drawing tools.

![Mappls Map](https://img.shields.io/badge/Mappls-API-brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

## ✨ Features

### Core Functionality
- **Real-time Geolocation** - Track your current location with accuracy indicators
- **Interactive Map** - Click anywhere to get address and location details
- **Search & Autocomplete** - Search for locations with intelligent suggestions
- **Route Planning** - Find optimal routes between two locations with distance and duration
- **Points of Interest (POI)** - Search for nearby restaurants, ATMs, petrol pumps, and more
- **Weather Layer** - Overlay live cloud cover data with adjustable opacity

### Advanced Tools
- **Custom Markers** - Save custom points with colored markers and notes (stored in localStorage)
- **Drawing Tools** - Draw polygons, polylines, rectangles, and circles on the map
- **Go to Coordinates** - Jump directly to specific latitude/longitude coordinates
- **Layer Control** - Toggle between different map layers and overlays
- **Scale Control** - Metric distance measurement on the map

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A Mappls REST API Key ([Get it here](https://apis.mappls.com/))

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/mappls-map-app.git
cd mappls-map-app
```

2. Open `index.html` in your preferred code editor

3. **Important:** Add your Mappls API Key
   - Locate line ~127 in `index.html`
   - Replace `YOUR_MAPPLS_REST_API_KEY` with your actual API key:
   ```javascript
   mappls.key = "YOUR_MAPPLS_REST_API_KEY"; // Replace with your REST API Key
   ```

4. Open `index.html` in your web browser

That's it! No build process required - just open and use.

## 📖 Usage Guide

### Location Tracking
The app automatically requests your location when loaded. Grant permission to enable real-time tracking with accuracy display.

### Searching Locations
1. Type in the "Search Mappls" box
2. Select from autocomplete suggestions
3. Click "Go" to navigate to the location

### Creating Routes
1. Open the "Routing" section
2. Enter start and end locations (autocomplete available)
3. Click "Get Route" to see the path, distance, and duration

### Saving Custom Points
1. Click "Add a Custom Point"
2. Choose a marker color
3. Click anywhere on the map
4. Enter a name/note for the point
5. Points are automatically saved to localStorage

### Finding Points of Interest
1. Open "Points of Interest (POI)" section
2. Enter a category (e.g., "restaurant", "atm", "hospital")
3. Click "Find Near Map Center"
4. Results appear as red markers on the map

### Drawing on the Map
Use the drawing tools in the top-left corner to:
- Draw polygons, polylines, rectangles, and circles
- Edit existing shapes
- Delete unwanted drawings

### Weather Layer
Adjust the "Weather Opacity" slider to show/hide cloud cover data from OpenWeatherMap.

## 🛠️ Technologies Used

- **[Mappls JavaScript API](https://apis.mappls.com/)** - Core mapping platform
- **HTML5** - Structure and geolocation API
- **Vanilla JavaScript (ES6)** - Logic and interactivity
- **CSS3** - Styling and responsive design
- **LocalStorage API** - Persistent marker storage
- **OpenWeatherMap API** - Weather layer (optional)

## 📁 Project Structure

```
mappls-map-app/
├── index.html          # Main application file (HTML + CSS + JavaScript)
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

## 🔑 API Configuration

This project uses the following APIs:

1. **Mappls API** (Required)
   - Get your key: https://apis.mappls.com/
   - Services used: Map SDK, Geocoding, Routing, POI Search, Autosuggest

2. **OpenWeatherMap API** (Optional - for weather layer)
   - The weather layer is commented out by default
   - To enable: Get a key from https://openweathermap.org/api

## 🌐 Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

*Note: Requires modern browser with Geolocation API support*

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Important Notes

- **API Key Security**: Never commit your actual API keys to version control
- **Geolocation**: Requires HTTPS in production (except localhost)
- **Browser Permissions**: Users must grant location access for geolocation features
- **Rate Limits**: Mappls API has usage limits - check your plan

## 🐛 Known Issues

- Weather layer opacity adjustment may not work on all browsers
- Drawing tools are initialized only after map loads
- localStorage has size limitations (~5-10MB per domain)

## 📧 Contact & Support

If you have questions or need help:
- Open an issue on GitHub
- Check [Mappls Documentation](https://apis.mappls.com/docs/)

## 🙏 Acknowledgments

- [Mappls (MapmyIndia)](https://www.mappls.com/) for their excellent mapping platform
- OpenWeatherMap for weather data
- The open-source community

---

Made with ❤️ by [Your Name]

*Star ⭐ this repository if you find it helpful!*
