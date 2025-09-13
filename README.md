# Magic 8 Ball

A physics-based interactive Magic 8 Ball web application with realistic shake detection and drag mechanics.

## Features

- **Physics-based interactions** - Drag the ball around with realistic momentum and spring-back physics
- **Device shake detection** - Shake your phone or device to get answers (iOS permission handling included)
- **20 classic responses** - All the traditional Magic 8 Ball answers you remember
- **Responsive design** - Works on desktop, tablet, and mobile devices
- **Dark/light theme support** - Automatically adapts to system preferences
- **Smooth animations** - Liquid swirl effects and rotating triangle window
- **Cross-platform compatibility** - Works on iOS, Android, and desktop browsers

## Demo

[Live Demo](https://yourusername.github.io/magic-8-ball) *(Replace with your GitHub Pages URL)*

## Usage

1. Think of a yes/no question
2. Either:
   - **Shake your device** (mobile/tablet)
   - **Drag the ball around vigorously** (any device)
3. Watch the answer appear in the triangle window

### iOS Users

On iOS devices, you'll see a shake detection button in the bottom left. Tap it to enable device motion permissions for the full shake experience.

## Installation

### Option 1: Direct Use
Simply download `index.html` and open it in any modern web browser.

### Option 2: GitHub Pages
1. Fork this repository
2. Go to Settings > Pages in your forked repo
3. Select "Deploy from branch" and choose `main`
4. Your Magic 8 Ball will be available at `https://yourusername.github.io/magic-8-ball`

### Option 3: Local Development
```bash
git clone https://github.com/yourusername/magic-8-ball.git
cd magic-8-ball
# Open index.html in your browser or serve with:
python -m http.server 8000
# Then visit http://localhost:8000
```

## Technical Details

### Browser Compatibility
- **Modern browsers**: Chrome 60+, Firefox 55+, Safari 12+, Edge 79+
- **Mobile**: iOS Safari 12+, Chrome Mobile 60+
- **Device Motion**: Requires HTTPS for shake detection on iOS 13+

### Technologies Used
- Pure HTML5, CSS3, and JavaScript (no frameworks)
- SVG graphics for the 8-ball design
- CSS animations and transitions
- Device Motion API for shake detection
- Responsive design with CSS Grid and Flexbox

### Physics Implementation
The ball uses realistic physics simulation with:
- Spring forces for returning to center
- Velocity damping for natural deceleration
- Elastic drag boundaries
- Rotation momentum from flick gestures

## Responses

The Magic 8 Ball includes all 20 classic responses:

**Positive (10):**
- It is certain
- It is decidedly so
- Without a doubt
- Yes definitely
- You may rely on it
- As I see it yes
- Most likely
- Outlook good
- Yes
- Signs point to yes

**Neutral (5):**
- Reply hazy try again
- Ask again later
- Better not tell you now
- Cannot predict now
- Concentrate and ask again

**Negative (5):**
- Don't count on it
- My reply is no
- My sources say no
- Outlook not so good
- Very doubtful

## Customization

### Adding Custom Responses
Edit the `responses` array in the JavaScript section:

```javascript
const responses = [
    "YOUR CUSTOM RESPONSE",
    // ... existing responses
];
```

### Styling
The app uses CSS custom properties for easy theming:

```css
:root {
    --bg-0: 12 12 14;
    --bg-1: 20 20 24;
    --text-color: 255 255 255;
    /* Modify these values for custom colors */
}
```

### Physics Tuning
Adjust physics constants for different feel:

```javascript
const SPRING = 0.05;        // Spring force (higher = snappier)
const DAMPING = 0.93;       // Velocity retention (lower = more friction)
const ROT_DAMPING = 0.985;  // Rotation decay (lower = stops spinning faster)
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Test on multiple devices/browsers
5. Commit: `git commit -am 'Add new feature'`
6. Push: `git push origin feature-name`
7. Submit a Pull Request

### Development Guidelines
- Keep the single-file structure for simplicity
- Test shake detection on real iOS devices
- Ensure responsive design works on various screen sizes
- Maintain accessibility with proper ARIA labels

## Known Issues

- **iOS Simulator**: Shake detection doesn't work in iOS Simulator (hardware limitation)
- **HTTPS Required**: Device motion requires HTTPS on iOS 13+ for security
- **Permission Persistence**: iOS may ask for motion permission again after Safari updates

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Acknowledgments

- Inspired by the classic Mattel Magic 8 Ball toy
- SVG graphics and physics simulation built from scratch
- Responsive design patterns from modern web standards

---

**Note**: For the best experience, use on a physical device with shake detection enabled. Desktop users can drag the ball around for the same effect.