# Weather App 🌤️

A simple, responsive weather application that allows users to get current weather information for any city worldwide using the OpenWeatherMap API.

## 🌟 Features

- **Real-time Weather Data**: Get current temperature and weather conditions for any city
- **Geocoding Support**: Uses OpenWeatherMap's geocoding API to find locations accurately
- **Responsive Design**: Clean, modern interface that works on desktop and mobile devices
- **Error Handling**: User-friendly error messages for invalid locations or API issues
- **Temperature in Celsius**: Displays temperature in metric units

## 🚀 Demo

Enter any city name and click "Get Weather" to see:
- Current temperature in Celsius
- Weather description (e.g., "clear sky", "light rain")

## 📋 Prerequisites

Before running this application, you need:
- A web browser (Chrome, Firefox, Safari, etc.)
- An internet connection
- An OpenWeatherMap API key (see setup instructions below)

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/WeatherApp.git
   cd WeatherApp
   ```

2. **Get an API Key**
   - Visit [OpenWeatherMap](https://openweathermap.org/api)
   - Sign up for a free account
   - Generate an API key

3. **Configure the API Key**
   - Open `script.js`
   - Replace the existing API key with your own:
   ```javascript
   const apiKey = 'YOUR_API_KEY_HERE';
   ```

4. **Run the Application**
   - Open `index.html` in your web browser
   - Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

## 📁 Project Structure

```
WeatherApp/
├── index.html          # Main HTML structure
├── script.js           # JavaScript functionality
├── style.css           # CSS styling
└── README.md           # Project documentation
```

## 🔧 Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Styling with gradients, flexbox, and responsive design
- **JavaScript (ES6+)**: Async/await for API calls and DOM manipulation
- **OpenWeatherMap API**: Weather data and geocoding services

## 🎨 Design Features

- **Modern UI**: Clean, card-based design with subtle shadows
- **Gradient Background**: Sky-blue to white gradient for weather theme
- **Responsive Layout**: Centered design that adapts to different screen sizes
- **Interactive Elements**: Hover effects on buttons for better UX

## 🌐 API Integration

The app uses two OpenWeatherMap API endpoints:

1. **Geocoding API**: Converts city names to coordinates
   ```
   https://api.openweathermap.org/geo/1.0/direct
   ```

2. **Current Weather API**: Fetches weather data using coordinates
   ```
   https://api.openweathermap.org/data/2.5/weather
   ```

## 🔒 Security Note

**Important**: The current implementation includes the API key directly in the client-side code. For production use, consider:
- Using environment variables
- Implementing a backend proxy to hide the API key
- Using API key restrictions in OpenWeatherMap dashboard

## 🚀 Future Enhancements

- [ ] 5-day weather forecast
- [ ] Weather icons and animations
- [ ] Geolocation support for current location
- [ ] Temperature unit toggle (Celsius/Fahrenheit)
- [ ] Weather history and favorites
- [ ] Dark/light theme toggle
- [ ] Offline support with service workers

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Created with ❤️ by [Your Name]

## 🙏 Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for providing the weather API
- Icons and inspiration from various weather applications

---

**Note**: Remember to replace `YOUR_API_KEY_HERE` in `script.js` with your actual OpenWeatherMap API key before using the application.