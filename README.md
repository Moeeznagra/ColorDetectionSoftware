# Color Detection Software
<img width="992" height="622" alt="image" src="https://github.com/user-attachments/assets/92ff099e-c4c9-40eb-bf91-050ed52aa3e2" />
<br>

A Python-based desktop application that detects and extracts the dominant color palette from any image. Built with Tkinter for an intuitive graphical user interface, this tool helps designers, developers, and artists identify the top 10 colors present in their images.

## Features

- 🎨 **Color Palette Extraction**: Automatically detects the top 10 dominant colors from any image
- 🖼️ **Image Preview**: View your selected image within the application
- 🎯 **Hex Code Display**: Get hex color codes for each detected color for easy use in design projects
- 💻 **User-Friendly GUI**: Clean and intuitive interface built with Tkinter
- 📁 **Multiple Format Support**: Works with PNG, JPG, and other common image formats
- 🔍 **Visual Color Swatches**: See color swatches alongside their hex codes

## Requirements

- Python 3.x
- tkinter (usually included with Python)
- Pillow (PIL)
- colorthief

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Moeeznagra/ColorDetectionSoftware.git
   cd ColorDetectionSoftware
   ```

2. **Install required dependencies**:
   ```bash
   pip install pillow colorthief
   ```

   Or create a `requirements.txt` file with:
   ```
   pillow
   colorthief
   ```
   
   Then install using:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the application**:
   ```bash
   python main.py
   ```

2. **Select an image**:
   - Click the "Select Image" button
   - Browse and choose an image file (PNG, JPG, etc.)
   - The image will be displayed in the preview area

3. **Extract colors**:
   - Click the "Find Colours" button
   - The top 10 dominant colors will be displayed as color swatches
   - Hex codes for each color will appear next to the swatches

4. **Use the colors**:
   - Copy the hex codes for use in your design projects
   - The colors are ordered by dominance (most prominent first)

## How It Works

The application uses the ColorThief library to analyze the color distribution in the selected image. It:

1. Reads the image file using PIL (Pillow)
2. Analyzes the image to extract a palette of dominant colors
3. Converts RGB values to hexadecimal color codes
4. Displays the results as visual swatches with their corresponding hex codes

## Application Window

The interface consists of:
- **Header**: Application title and logo
- **Color Panels**: Two columns displaying 5 colors each with their hex codes
- **Image Selection Area**: Preview area for the selected image
- **Control Buttons**: 
  - "Select Image": Opens file dialog to choose an image
  - "Find Colours": Analyzes the selected image and displays colors

## Technical Details

- **GUI Framework**: Tkinter
- **Image Processing**: PIL/Pillow
- **Color Analysis**: ColorThief
- **Window Size**: 800x470 pixels (fixed)
- **Supported Image Formats**: PNG, JPG, and more

## File Structure

```
ColorDetectionSoftware/
├── main.py           # Main application file
├── icon.png          # Application icon
├── logo.png          # Application logo
├── Layer 1.png       # Sample/demo image
├── Layer 5.png       # Sample/demo image
├── layer2.png        # Sample/demo image
└── README.md         # This file
```

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## Author

**Moeez Nagra**

## License

This project is available for use and modification. Please check with the author for specific licensing terms.

---

*Enjoy discovering the colors in your images!* 🎨
