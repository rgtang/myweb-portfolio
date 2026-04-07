# Frontend Developer Portfolio

A modern, responsive personal portfolio website for frontend developers with tech-inspired design.

## Features

- **Responsive Design**: Fully responsive layout that works on mobile, tablet, and desktop
- **Modern UI**: Tech-inspired dark theme with gradient accents and glowing effects
- **Interactive Elements**: Smooth animations, form validation, and hover effects
- **Complete Sections**:
  - Hero section with tech stack display
  - About me with experience statistics
  - Contact information and message form
  - QR code area for quick connection
  - Social media links

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, CSS Variables)
- JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Inter, JetBrains Mono)

## Project Structure

```
myweb-portfolio/
├── index.html          # Main HTML file
├── style.css           # Stylesheet with tech theme
├── script.js           # Interactive JavaScript
├── README.md           # This file
├── .gitignore          # Git ignore rules
└── 4a412d0f-d45a-4423-8382-abbcefa9eb26.jpeg.a.jpeg  # Sample image
```

## How to Use

### 1. Customize Your Information
Edit `index.html` to update:
- Your name and title
- Contact information (email, GitHub, LinkedIn)
- Experience statistics
- Social media links

### 2. Replace Images
1. Replace `4a412d0f-d45a-4423-8382-abbcefa9eb26.jpeg.a.jpeg` with your own image
2. Update the image path in `index.html` line 55

### 3. Customize Colors
Edit CSS variables in `style.css` lines 6-17:
```css
:root {
    --primary: #0a0a0f;
    --secondary: #15151e;
    --accent: #00d9ff;
    /* ... */
}
```

### 4. Add QR Code
Replace the QR code placeholder with your actual QR code image.

## Upload to GitHub via Web Interface

Since network connectivity issues prevent direct git push, follow these steps to upload via GitHub website:

### Step 1: Prepare Files
1. Ensure all files are in the `e:\myweb` directory
2. Files needed: `index.html`, `style.css`, `script.js`, `README.md`, `.gitignore`, and your image file

### Step 2: Upload to GitHub
1. Visit your repository: `https://github.com/rgtang/myweb-portfolio`
2. Click **"Upload files"** button (next to "Add file" dropdown)
3. Drag and drop all project files from `e:\myweb` into the upload area
4. Add a commit message: "Initial commit: Personal portfolio website"
5. Click **"Commit changes"**

### Alternative: Zip and Upload
1. Right-click the `e:\myweb` folder and select "Send to" → "Compressed (zipped) folder"
2. Upload the zip file to GitHub:
   - Click **"Add file"** → **"Upload files"**
   - Select the zip file
   - GitHub will extract the files automatically

## Local Development

To run the website locally:
1. Open `index.html` in any modern web browser
2. Or use a local development server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js with http-server
   npx http-server
   ```

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## License

This project is available for personal and commercial use. Customize as needed for your portfolio.

---

**Note**: This portfolio is designed to showcase frontend development skills with modern web technologies. Feel free to modify and extend it to match your personal style and requirements.