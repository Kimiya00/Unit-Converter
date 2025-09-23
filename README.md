# Unit Converter

A simple, responsive **Unit Converter** built with HTML, CSS (Tailwind + custom styles), and JavaScript.  
Convert between **temperature, length, and mass** with a clean UI.

---

## Features
- Convert between units (°C ↔ °F, meters ↔ feet, kg ↔ lb).
- Instant results as you type.
- Mobile-friendly, responsive design.
- Clear “reset” function.
- Small note showing conversion context.

---

## Tech Stack
- **HTML5** – structure  
- **Tailwind CSS + custom CSS** – styling  
- **Vanilla JavaScript** – logic  

---

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Kimiya00/unit-converter.git


## Why I Built This
I wanted a small project to:

- Practice **DOM manipulation** and **modular JavaScript**.  
- Combine **utility-first styling (Tailwind)** with **custom CSS**.  
- Build something **practical and easy to expand**.  

---

## Challenges & Solutions

**Challenge:** Handling conversions with different formulas (e.g., °C ↔ °F isn’t linear like meters ↔ feet).  
**Solution:** Designed a **base-unit system** (convert everything to Celsius/meters/kg first, then to target).

**Challenge:** Keeping UI readable across devices.  
**Solution:** Combined **Tailwind responsive utilities** with **custom media queries**.  

---

## Future Improvements
- Add more categories (speed, volume, time).  
- Support **dark mode**.  
- Save last-used category/units in **localStorage**.  
