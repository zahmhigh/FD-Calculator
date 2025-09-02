# Fixed Deposit Calculator by Zamai Banje

A modern, responsive web application for calculating Fixed Deposit (FD) returns with real-time calculations and a premium user interface.

## 🚀 Features

- **Real-time Calculations**: Instant updates as you type
- **Modern UI Design**: Premium glass morphism design with gradient backgrounds
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Professional Formatting**: Currency formatting and date display (e.g., "5th September 2026")
- **Input Validation**: Robust validation with user-friendly error handling
- **Keyboard Shortcuts**: Ctrl+R to reset, Enter to navigate between fields
- **Offline Capable**: Works without internet connection
- **Cross-browser Compatible**: Works on all modern browsers

## 📊 Calculation Features

- **Gross Interest**: Calculated using (days ÷ 365) × rate × principal
- **Withholding Tax**: 10% of gross interest
- **Net Interest**: Gross interest minus withholding tax
- **Maturity Date**: Value date plus investment duration
- **Total Maturity Value**: Principal plus net interest

## 🎨 Design Features

- **Glass Morphism**: Semi-transparent cards with backdrop blur
- **Gradient Backgrounds**: Beautiful purple-to-blue gradient
- **Smooth Animations**: Fade-in animations and hover effects
- **Color-coded Results**: Currency values in green, dates in blue
- **Professional Typography**: Inter font with proper weight hierarchy
- **Touch-friendly**: Optimized for mobile interactions

## 🛠️ Technical Details

### Built With
- **HTML5**: Semantic markup with proper accessibility
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **Vanilla JavaScript**: No dependencies, pure JavaScript for calculations
- **Responsive Design**: Mobile-first approach with breakpoints

### Browser Support
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+ (2-column grid layout)
- **Tablet**: 768px-1199px (single column with optimized spacing)
- **Mobile**: 480px-767px (stacked layout with touch-friendly inputs)
- **Small Mobile**: <480px (compact layout)

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- No additional software required

### Installation
1. Download the `index.html` file
2. Open it in any modern web browser
3. Start calculating!

### Usage
1. **Enter Principal Amount**: Type your investment amount (e.g., 1,000,000)
2. **Set Interest Rate**: Enter the annual interest rate as a percentage (e.g., 17)
3. **Choose Duration**: Specify the investment period in days (e.g., 30)
4. **Select Value Date**: Choose the start date of your investment
5. **View Results**: See real-time calculations in the results section

## ⌨️ Keyboard Shortcuts

- **Ctrl+R** (or Cmd+R on Mac): Reset all fields to default values
- **Enter**: Navigate to the next input field
- **Tab**: Standard tab navigation between fields

## 📋 Input Requirements

- **Principal Amount**: Positive number (required)
- **Interest Rate**: Positive percentage (required)
- **Duration**: Positive number of days (required)
- **Value Date**: Valid date (required)

## 🧮 Formula Reference

| Calculation | Formula |
|-------------|---------|
| Gross Interest | (days ÷ 365) × rate × principal |
| Withholding Tax | 10% × Gross Interest |
| Net Interest | Gross Interest − WHT |
| Maturity Date | Value Date + Duration |
| Maturity Value | Principal + Net Interest |

## 🎯 Features in Detail

### Real-time Updates
- Calculations update instantly as you type
- No need to click buttons or submit forms
- Smooth animations for value changes

### Input Validation
- Validates all inputs in real-time
- Shows placeholder values for invalid inputs
- Prevents calculation errors

### Mobile Optimization
- Touch-friendly interface
- Optimized for small screens
- Responsive typography and spacing

### Accessibility
- Proper ARIA labels
- Keyboard navigation support
- High contrast colors
- Screen reader friendly

## 🔧 Customization

The calculator uses CSS custom properties for easy theming:

```css
:root {
  --primary: #667eea;
  --secondary: #764ba2;
  --accent: #f093fb;
  --success: #10b981;
  /* ... more variables */
}
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Zamai Banje**
- Created a professional financial calculator
- Modern web development practices
- Responsive design expertise

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📞 Support

If you have any questions or need support, please open an issue or contact the author.

## 🎉 Acknowledgments

- Built with modern web standards
- Inspired by professional financial applications
- Designed for user experience and accessibility

---

**Built with ❤️ by Zamai Banje**

*Professional financial calculator for modern web applications*

