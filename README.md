# Counter App

A simple yet interactive counter application built with vanilla JavaScript, HTML, and CSS. This app allows users to increment, decrement, and reset a counter value with real-time color feedback.

## Features

- **Increment**: Increase the counter value by 1 (displays in green when positive)
- **Decrement**: Decrease the counter value by 1 (displays in red when negative)
- **Reset**: Reset the counter back to 0 (displays in black)
- **Color-coded Display**: The counter value changes color based on its state:
  - **Green**: When the counter is positive (> 0)
  - **Red**: When the counter is negative (< 0)
  - **Black**: When the counter is zero (= 0)

## Project Structure

```
Counter/
├── index.html      # Main HTML file with the counter UI
├── script.js       # JavaScript logic for counter operations
├── styles.css      # Styling for the application
└── README.md       # Project documentation (this file)
```

## Files Description

### index.html
- Defines the structure of the counter application
- Uses Bootstrap 4.5.2 for responsive design
- Contains three buttons: DECREASE, RESET, and INCREASE
- Displays the counter value in a large, prominent heading

### script.js
- Contains three main functions:
  - `onIncrement()`: Increments the counter and updates the color
  - `onDecrement()`: Decrements the counter and updates the color
  - `onReset()`: Resets the counter to 0 and sets color to black
- Dynamically updates the counter display and its color based on the value

### styles.css
- Provides styling for the counter interface
- Features a light gray background (#f1f5f8)
- Styled buttons with black borders and rounded corners
- Large, bold typography for the counter heading and value

## Dependencies

- **Bootstrap 4.5.2**: For styling and responsive layout (CDN link included in HTML)
- **jQuery 3.5.1**: Required by Bootstrap (CDN link included in HTML)
- **Popper.js**: Required by Bootstrap (CDN link included in HTML)

## How to Use

1. Open `index.html` in any modern web browser
2. Click the **INCREASE** button to increment the counter
3. Click the **DECREASE** button to decrement the counter
4. Click the **RESET** button to reset the counter to 0
5. Observe the counter value's color changing based on its state

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge, etc.)

### Installation
No installation required! Simply:
1. Clone or download this project
2. Open `index.html` in your web browser
3. Start using the counter

## Browser Compatibility

This application works on all modern browsers that support:
- HTML5
- ES5 JavaScript
- CSS3

## Future Enhancements

Potential features to add:
- Increment/decrement by custom values
- Step size adjustment
- Local storage to persist counter value
- Keyboard shortcuts (arrow keys)
- Animation effects for button clicks
- Dark mode theme

## License

This project is open source and available under the MIT License.

## Author

Created as a learning project for JavaScript fundamentals.
