# Journey to Pascha ☦

A beautiful, interactive web application tracking the Orthodox Lenten journey to Pascha (Easter) 2026. Experience the richness of the Triodion period with an elegant countdown, detailed timeline, and spiritual guidance for each Sunday and feast day.

## Features

### Real-Time Pascha Countdown
A live countdown showing days, hours, minutes, and seconds until the Feast of Feasts - Holy Pascha (April 12, 2026).

### Current Sunday Display
Prominently displays the upcoming Sunday or feast day with:
- Full liturgical name
- Descriptive explanation of the day's spiritual significance
- Gospel reading citation
- Beautiful animated card design

### Complete Lenten Timeline
An interactive timeline featuring all significant dates from the pre-Lenten period through Holy Week:
- **Pre-Lenten Sundays**: Zacchaeus, Publican & Pharisee, Prodigal Son, Last Judgment, Forgiveness Sunday
- **Great Lent**: Five Sundays including Orthodoxy, Gregory Palamas, Holy Cross, John Climacus, and Mary of Egypt
- **Holy Week**: Lazarus Saturday through Holy Saturday
- **Pascha**: The glorious Resurrection

### Visual Design
- Orthodox-themed color palette (liturgical gold, burgundy, and purple)
- Elegant serif typography using Cinzel and Cormorant Garamond
- Orthodox Cross symbol (☦)
- Subtle background patterns and shimmer effects
- Fully responsive design for all devices

## Quick Start

### Option 1: Open Locally
Simply open `index.html` in any modern web browser. No build process or dependencies required.

### Option 2: Serve Locally
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

### Option 3: Deploy Online
This is a static single-file application that can be hosted anywhere:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

## Technical Details

- **Pure HTML/CSS/JavaScript** - No frameworks or dependencies
- **Single file application** - Everything in one `index.html`
- **Fully responsive** - Works on desktop, tablet, and mobile
- **Self-contained** - Uses only web-safe fonts and inline styles
- **Performance optimized** - Minimal resource usage, smooth animations

## About the Orthodox Lenten Season

The Lenten journey in the Orthodox Church is a 40-day spiritual preparation for Pascha (Easter), preceded by several preparatory Sundays. This application guides you through:

1. **Triodion Period**: The liturgical season beginning with the Sunday of the Publican and Pharisee
2. **Great Lent**: 40 days of fasting, prayer, and almsgiving
3. **Holy Week**: The most sacred week commemorating Christ's Passion
4. **Pascha**: The Feast of Feasts celebrating Christ's Resurrection

Each Sunday and feast day is accompanied by Gospel readings and spiritual reflections drawn from Orthodox tradition.

## Customization

### Updating for Future Years
To update the calendar for a different year, modify the date arrays in the JavaScript section:

```javascript
// Line 444: Change Pascha date
const pascha2026 = new Date('2026-04-12T00:00:00');

// Lines 447-602: Update the lentDates array with new dates
```

### Styling
All styling is contained in the `<style>` section. Key CSS variables for colors:
```css
--gold: #c9a227;
--burgundy: #722f37;
--purple: #4a3f6b;
--cream: #f8f4e9;
```

## Browser Compatibility

Works in all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is open source and available for use by Orthodox Christian communities, parishes, and individuals seeking to deepen their Lenten observance.

## Acknowledgments

Built with reverence for the Orthodox Christian tradition and the spiritual journey of Great Lent.

---

*"The gates of repentance, do Thou open unto me, O Giver of Life..."*

**ΧΡΙΣΤΟΣ ΑΝΕΣΤΗ!** *(Christ is Risen!)*
