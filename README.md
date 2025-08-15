# 🌫️ Fog Water Harvester Calculator

A web application that calculates atmospheric water collection rates from fog nets based on real-time weather conditions and fog harvesting physics.

## 🌊 What It Does

This app uses the fundamental fog net physics equation to calculate how much water you can harvest from atmospheric fog:

```
V̇ = A × U⊥ × LWC × η × ζ
```

Where:
- **V̇** = Water capture rate (L/s)
- **A** = Net area perpendicular to wind (m²)
- **U⊥** = Wind speed normal to net (m/s)
- **LWC** = Liquid water content of fog (kg/m³)
- **η** = Mesh capture efficiency (0-1)
- **ζ** = Drainage efficiency (0-1)

## 🚀 Features

- **Real-time weather data** integration with OpenWeatherMap API
- **Location-based calculations** for any city worldwide
- **Multiple mesh types** with different efficiency ratings
- **Scenario comparisons** (current vs optimal conditions)
- **Smart LWC estimation** based on humidity, temperature, and visibility
- **Responsive design** that works on mobile and desktop

## 🌐 Live Demo

[Try it here!](https://yourusername.github.io/fog-water-calculator)

## 📱 Screenshots

![Calculator Interface](screenshot.png)

## 🛠️ How to Use

1. **Enter your location** (e.g., "San Diego, CA")
2. **Click "Get Current Weather Data"** to fetch real conditions
3. **Configure your system**:
   - Net area in square meters
   - Mesh type (affects capture efficiency)
   - Wind angle if not perpendicular
4. **View results** showing water collection rates per hour and day

## 🔧 Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/fog-water-calculator.git
   cd fog-water-calculator
   ```

2. Open `index.html` in your browser

3. To use real weather data, get a free API key from [OpenWeatherMap](https://openweathermap.org/api) and replace the key in the JavaScript

## 🌍 Real-World Applications

This calculator is based on actual fog harvesting research and can help with:

- **Water security projects** in arid coastal regions
- **Permaculture and farming** applications
- **Educational demonstrations** of atmospheric water harvesting
- **Research and development** of fog net systems

## 📊 Supported Scenarios

The app includes calculations for:

- Current real-time conditions
- Optimal morning marine layer conditions
- Winter storm scenarios with high collection rates
- Low-wind/noon conditions (typically poor for harvesting)

## 🧮 Technical Notes

- **LWC Estimation**: Since direct liquid water content measurement requires specialized equipment, the app estimates LWC based on humidity, temperature, and visibility data
- **Mesh Efficiency**: Values based on field research with standard Raschel mesh and optimized fog harp designs
- **Drainage Factor**: Accounts for real-world losses from splash, re-entrainment, and collection inefficiencies

## 📚 References

Based on atmospheric water harvesting research and fog net physics principles used in projects worldwide, particularly in Chile, Peru, Morocco, and California.

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve the calculator!

## 📄 License

MIT License - feel free to use and modify for your projects.

## 🙏 Acknowledgments

- OpenWeatherMap for weather data API
- Atmospheric water harvesting research community
- Fog net projects worldwide that provided real-world validation data

---

*Calculate. Collect. Conserve.* 💧