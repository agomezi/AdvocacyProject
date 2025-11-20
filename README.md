# Housing Crisis Advocacy Project

A web-based advocacy platform raising awareness about the housing crisis in America. This project was created as my first complete web development project using HTML, CSS, and JavaScript, with a focus on **ADA compliance** and accessibility.

## About the Project

This website serves as an educational resource and advocacy tool to address homelessness and the housing affordability crisis in the United States. It provides statistics, explores root causes, and offers ways for visitors to take action through petition signing and resource discovery.

### Key Statistics Highlighted
- Over 100 million people are homeless worldwide
- Approximately 582,000 people are experiencing homelessness in America (30% from California)
- Growing gap between housing costs and income since the 1980s

*Note: Information presented reflects data from 2024 and earlier.*

## Features

### Core Functionality
- **Educational Content**: Video embed and written content explaining the housing crisis
- **Causes Section**: Visual breakdown of major contributing factors (addiction, foreclosure, job loss)
- **Petition System**: Interactive form allowing visitors to sign a petition with real-time signature counter
- **Resource Links**: Curated articles and links to homeless shelters and advocacy organizations

### Interactive Elements
- **Dark Mode Toggle**: Switch between light and dark themes for comfortable viewing
- **Reduce Motion Button**: Accessibility feature to disable animations for users with motion sensitivities
- **Scroll-Reveal Animations**: Content smoothly animates into view as users scroll
- **Form Validation**: 
  - Name validation (letters and spaces only)
  - Email validation (must include @ and .com)
  - Minimum character requirements
  - Visual error indicators with red borders and pink backgrounds
- **Thank You Modal**: Displays a personalized thank you message with animated image after petition signing (auto-closes after 10 seconds)

## Technologies Used

- **HTML5**: Semantic structure and content organization
- **CSS3**: Styling, flexbox layouts, animations, and responsive design
- **JavaScript (ES6)**: Form validation, DOM manipulation, event handling, and interactive features
- **Google Fonts**: Fira Sans Condensed for typography
- **YouTube Embed**: Integrated video content

## Project Structure

```
AdvocacyProject/
├── index.html          # Main HTML structure
├── style.css           # All styling and animations
├── script.js           # JavaScript functionality
├── reset.css           # CSS reset styles
├── reset-webview.css   # Additional reset styles
├── images/
│   ├── HeaderHouse.jpg # Header image
│   ├── Happy.jpg       # Modal success image
│   └── icon.jpg        # Favicon
└── README.md           # Project documentation
```

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/AdvocacyProject.git
   ```

2. Open `index.html` in your web browser

3. No additional setup or dependencies required!

## Code Highlights

### Form Validation
The petition form includes comprehensive validation:
- Checks all fields have at least 2 characters
- Validates name contains only letters and spaces using regex
- Ensures email includes both "@" and ".com"
- Provides visual feedback with error styling

### Scroll-Reveal Animation
Elements with the `.revealable` class animate into view as users scroll, with customizable parameters for distance, duration, and timing functions.

### Accessibility Features (ADA Compliant)
- **Reduce Motion Button**: Allows users with vestibular disorders or motion sensitivities to disable scroll animations
- **Semantic HTML Structure**: Proper use of heading hierarchy and semantic elements for screen readers
- **Clear Visual Feedback**: High-contrast error indicators for form validation
- **Keyboard Navigation**: All interactive elements accessible via keyboard
- **Alt Text Ready**: Image structure supports alternative text for screen readers

## Learning Outcomes

As my first HTML, CSS, and JavaScript project, I gained experience with:
- Structuring web pages with semantic HTML
- CSS layout techniques (Flexbox, positioning)
- DOM manipulation and event listeners
- Form validation and user input handling
- CSS animations and transitions
- Responsive design principles
- **ADA compliance and accessibility best practices**

## Future Improvements

Potential enhancements for future versions:
- Backend integration to store petition signatures permanently
- More comprehensive email validation
- Mobile-responsive improvements
- Additional accessibility features (ARIA labels, keyboard navigation)
- Data visualization for housing crisis statistics
- Multi-language support

## Resources & Links

- [National Alliance to End Homelessness](https://endhomelessness.org/)
- [Homeless Shelter Directory](https://www.homelessshelterdirectory.org/)

## License

This project is open source and available for educational purposes.

## Contact

Feel free to reach out with any questions or suggestions for improving this advocacy platform!

---
