# 🎨 Image Saturation Adjuster

A modern web application that allows you to upload images and adjust their saturation, brightness, and contrast in real-time. Perfect for local testing and image editing without needing to install any software.

## ✨ Features

- **Drag & Drop Upload**: Simply drag and drop images onto the upload area
- **Real-time Processing**: See changes instantly as you adjust the sliders
- **Multiple Adjustments**: Control saturation, brightness, and contrast
- **Side-by-side Comparison**: View original and adjusted images simultaneously
- **Download Functionality**: Save your adjusted images locally
- **Responsive Design**: Works on desktop and mobile devices
- **No Dependencies**: Pure HTML, CSS, and JavaScript - no external libraries required

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No internet connection required - works completely offline

### Installation
1. Download all files to a folder on your computer
2. Double-click `index.html` to open in your browser
3. That's it! No installation or setup required

### Alternative Method
If you prefer to use a local server:
1. Open terminal/command prompt
2. Navigate to the project folder
3. Run a simple HTTP server:
   - **Python 3**: `python -m http.server 8000`
   - **Python 2**: `python -m SimpleHTTPServer 8000`
   - **Node.js**: `npx http-server`
4. Open `http://localhost:8000` in your browser

## 📖 How to Use

1. **Upload an Image**
   - Click the upload area or drag & drop an image file
   - Supported formats: JPG, PNG, GIF, WebP

2. **Adjust Settings**
   - **Saturation**: 0% (grayscale) to 300% (very saturated)
   - **Brightness**: 0% (black) to 200% (very bright)
   - **Contrast**: 0% (no contrast) to 200% (high contrast)

3. **Preview Changes**
   - See real-time updates as you move the sliders
   - Compare original vs. adjusted images side-by-side

4. **Download Result**
   - Click "Download Image" to save your adjusted image
   - Images are saved as PNG format for best quality

5. **Reset Adjustments**
   - Click "Reset" to return all sliders to 100%

## 🔧 Technical Details

- **Frontend**: Pure HTML5, CSS3, and ES6 JavaScript
- **Image Processing**: HTML5 Canvas API for real-time manipulation
- **File Handling**: FileReader API for local file processing
- **Responsive Design**: CSS Grid and Flexbox for modern layouts
- **Performance**: Optimized pixel manipulation for smooth real-time updates

## 🌟 Advanced Features

- **Drag & Drop Support**: Modern browser drag & drop API
- **Real-time Updates**: Efficient canvas manipulation for smooth performance
- **Memory Management**: Proper cleanup of object URLs and canvas data
- **Error Handling**: Graceful handling of unsupported file types
- **Accessibility**: Proper ARIA labels and keyboard navigation support

## 🐛 Troubleshooting

**Image not loading?**
- Ensure the file is a valid image format
- Check that your browser supports the image type
- Try refreshing the page

**Sliders not working?**
- Make sure you've uploaded an image first
- Check browser console for any JavaScript errors
- Try a different browser

**Download not working?**
- Ensure you have permission to download files
- Check browser download settings
- Try right-clicking the download button

## 📱 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ❌ Internet Explorer (not supported)

## 🤝 Contributing

This is a simple, self-contained application designed for local use. Feel free to modify and enhance it for your own needs!

## 📄 License

This project is open source and available under the MIT License.

---

**Enjoy editing your images! 🎨✨**
