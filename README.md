# Password Generator

A beautiful and modern password generator built with React. Generate secure passwords with customizable options including length, character types, and more.

## Features

- 🔐 Generate secure random passwords
- 📏 Adjustable password length (4-50 characters)
- ✅ Customizable character types:
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special symbols (!@#$%^&* etc.)
- 📋 One-click copy to clipboard
- 🎨 Modern, responsive design
- 📱 Mobile-friendly interface

## Getting Started

### Prerequisites

Make sure you have Node.js installed on your system. You can download it from [nodejs.org](https://nodejs.org/).

### Installation

1. Clone the repository or download the files
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

### Running the Application

Start the development server:

```bash
npm start
```

The application will open in your browser at `http://localhost:3000`.

### Building for Production

To create a production build:

```bash
npm run build
```

## How to Use

1. **Set Password Length**: Use the slider to choose your desired password length (4-50 characters)
2. **Select Character Types**: Check/uncheck the boxes to include or exclude:
   - Uppercase letters
   - Lowercase letters
   - Numbers
   - Special symbols
3. **Generate Password**: Click the "Generate Password" button
4. **Copy Password**: Click the "Copy" button to copy the generated password to your clipboard

## Security Features

- Uses cryptographically secure random number generation
- Ensures at least one character type is selected
- Generates truly random passwords based on your selected criteria

## Technologies Used

- React 18
- CSS3 with modern features (backdrop-filter, gradients)
- HTML5
- JavaScript ES6+

## Project Structure

```
password-generator/
├── public/
│   └── index.html
├── src/
│   ├── App.js          # Main application component
│   ├── App.css         # Application styles
│   ├── index.js        # Application entry point
│   └── index.css       # Global styles
├── package.json        # Dependencies and scripts
└── README.md          # This file
```

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE). 