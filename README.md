# PANIC Cyber Threat Map

**Proactive Attack Network Intelligence Console**

A stunning, real-time cyber attack visualization map with cinematic animations and modern UI design. Perfect for security operations centers, demonstrations, presentations, or educational purposes.

![PANIC Attack Map](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## ✨ Features

- 🗺️ **Interactive World Map** - Built on Datamaps with Winkel Tripel projection
- 🎯 **Manual Attack Control** - No random/dummy data, full control via API
- 💥 **Cinematic Animations** - Ripple effects and core explosions on impact
- 🎨 **Modern UI Design** - Glassmorphism, backdrop blur, and neon accents
- 🔴 **Color-Coded Attacks** - Red and green attack visualization
- 📊 **Live Attack Log** - Real-time scrolling attack feed
- ⚡ **Auto-Cleanup** - Configurable automatic cleanup after specified time
- 🔁 **Repeat Attacks** - Support for repeated attack simulations
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/wprimadi/panic-cyber-threat-map.git
cd panic-cyber-threat-map
```

### 2. Open in Browser

Simply open `index.html` in any modern web browser. No build process or server required!

```bash
# On macOS
open index.html

# On Linux
xdg-open index.html

# On Windows
start index.html
```

### 3. Start Simulating Attacks

Open your browser's developer console and start using the PANIC API:

```javascript
// Simple attack from Jakarta to Singapore
PANIC.attack(-6.2, 106.8, 1.35, 103.8);
```

## 📖 API Documentation

### `PANIC.attack(srcLat, srcLon, dstLat, dstLon, options)`

Simulate a cyber attack from source to destination coordinates.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `srcLat` | number | ✅ | Source latitude |
| `srcLon` | number | ✅ | Source longitude |
| `dstLat` | number | ✅ | Destination latitude |
| `dstLon` | number | ✅ | Destination longitude |
| `options` | object | ❌ | Configuration options (see below) |

#### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `color` | string | `'red'` | Attack color: `'red'` or `'green'` |
| `type` | string | `'Network Attack'` | Attack type description |
| `srcLabel` | string | `'SRC'` | Source location label |
| `dstLabel` | string | `'DST'` | Destination location label |
| `clearAfter` | number | `5000` | Auto-clear time in milliseconds |
| `repeatInterval` | number | `null` | Repeat interval in milliseconds (optional) |

#### Returns

Returns a handle object with:
- `id` - Unique identifier for the attack
- `stop()` - Function to manually stop the attack

### `PANIC.clearLogs()`

Clear all attack logs from the display panel.

```javascript
PANIC.clearLogs();
```

### `PANIC.stopAll()`

Stop all active attacks and clear all visual elements from the map.

```javascript
PANIC.stopAll();
```

## 💡 Usage Examples

### Basic Attack

```javascript
// Jakarta → Singapore
PANIC.attack(-6.2, 106.8, 1.35, 103.8);
```

### Customized Attack

```javascript
// New York → London with custom settings
PANIC.attack(40.7128, -74.0060, 51.5074, -0.1278, {
  color: 'green',
  type: 'DDoS Attack',
  srcLabel: 'New York',
  dstLabel: 'London',
  clearAfter: 8000
});
```

### Repeated Attack

```javascript
// Tokyo → Sydney, repeating every 2 seconds for 10 seconds
var handle = PANIC.attack(35.6762, 139.6503, -33.8688, 151.2093, {
  repeatInterval: 2000,
  clearAfter: 10000,
  color: 'red',
  type: 'Brute Force'
});

// Stop manually if needed
// handle.stop();
```

### Multiple Simultaneous Attacks

```javascript
// Simulate multiple attacks from different locations
PANIC.attack(39.9042, 116.4074, 37.5665, 126.9780, { 
  srcLabel: 'Beijing', 
  dstLabel: 'Seoul',
  color: 'red'
});

PANIC.attack(55.7558, 37.6173, 52.5200, 13.4050, { 
  srcLabel: 'Moscow', 
  dstLabel: 'Berlin',
  color: 'green'
});

PANIC.attack(37.7749, -122.4194, 34.0522, -118.2437, { 
  srcLabel: 'San Francisco', 
  dstLabel: 'Los Angeles',
  color: 'red'
});
```

### Clean Up

```javascript
// Clear only the logs
PANIC.clearLogs();

// Stop all attacks and clear everything
PANIC.stopAll();
```

## 🌍 Major City Coordinates

Here are some commonly used coordinates for quick testing:

| City | Latitude | Longitude |
|------|----------|-----------|
| Jakarta, Indonesia | -6.2088 | 106.8456 |
| Singapore | 1.3521 | 103.8198 |
| Tokyo, Japan | 35.6762 | 139.6503 |
| Beijing, China | 39.9042 | 116.4074 |
| Seoul, South Korea | 37.5665 | 126.9780 |
| Sydney, Australia | -33.8688 | 151.2093 |
| London, UK | 51.5074 | -0.1278 |
| Paris, France | 48.8566 | 2.3522 |
| New York, USA | 40.7128 | -74.0060 |
| Los Angeles, USA | 34.0522 | -118.2437 |
| Moscow, Russia | 55.7558 | 37.6173 |
| Dubai, UAE | 25.2048 | 55.2708 |

## 🎨 Customization

### Colors

The map uses CSS custom properties for easy theming. Edit the `:root` variables in the `<style>` section:

```css
:root {
  --bg-primary: #0a0a0f;
  --accent-primary: #00d4ff;
  --accent-secondary: #ff6b6b;
  --accent-success: #51cf66;
  /* ... more variables */
}
```

### Attack Types

Modify attack type descriptions in your API calls:

```javascript
PANIC.attack(lat1, lon1, lat2, lon2, {
  type: 'SQL Injection',
  // or 'Ransomware', 'Phishing', 'Zero-Day Exploit', etc.
});
```

## 🛠️ Technical Stack

- **D3.js v3** - Data visualization and SVG manipulation
- **Datamaps** - Interactive geographic data visualization
- **TopoJSON** - Topology-preserving geographic data format
- **Pure JavaScript** - No framework dependencies
- **CSS3 Animations** - Hardware-accelerated animations
- **Modern CSS** - Glassmorphism, backdrop filters, gradients

## 📋 Browser Support

- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

Requires a modern browser with support for:
- CSS3 animations
- SVG
- ES5 JavaScript
- Backdrop filters

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [Datamaps](https://datamaps.github.io/)
- Inspired by modern cybersecurity visualization tools

## 📧 Contact

For questions, suggestions, or issues, please open an issue on GitHub.

---

**⚠️ Disclaimer**: This tool is for visualization, demonstration, and educational purposes only. It does not represent real cyber attacks and should not be used for any malicious purposes.

**Made with ❤️ for the cybersecurity community**