🖼️ Image Processing Project

A desktop image editing application built with C++17 and Qt Widgets, providing a wide range of image processing filters and transformation tools through a simple and user-friendly graphical interface.

Users can load images, apply different effects, customize filter settings, preview their edits, and save the processed images without requiring command-line interaction.

---

✨ Features

- User-friendly graphical interface built with Qt Widgets.
- Load and display images from your local device.
- Apply 19 image processing filters and transformations.
- Customize filter parameters and settings.
- Crop, rotate, flip, resize, and skew images.
- Merge two images into one.
- Apply artistic and color effects.
- Save processed images to your device.
- Continue editing and applying multiple filters.

---

🛠️ Technologies Used

Technology| Description
C++17| Core programming language
Qt Framework| Application development framework
Qt Widgets| Graphical user interface
Custom "Image_Class.h"| Image processing and handling
stb_image| Image loading
stb_image_write| Image saving
MinGW 64-bit / GCC| Compiler
Qt Creator / Visual Studio Code| Development environment
Git & GitHub| Version control and collaboration

---

🎨 Available Filters

1. Grayscale

Converts a colored image into different shades of gray.

2. Black & White

Converts the image into pure black and white pixels.

3. Darken

Reduces the image brightness.

- Percentage range: "0% – 100%"
- "0%": Original image.
- "100%": Completely black.

4. Lighten

Increases the image brightness.

- Percentage range: "0% – 100%"
- "0%": Original image.
- "100%": Completely white.

5. Invert Colors

Reverses the RGB color values, creating a negative-like effect.

6. Crop

Removes unwanted parts of an image by selecting a rectangular region.

Settings:

- X-coordinate
- Y-coordinate
- Width
- Height

7. Purple Filter

Enhances purple tones by modifying the red, green, and blue color channels.

8. Flip

Mirrors the image in one of two directions:

- Horizontal Flip
- Vertical Flip

9. Merge

Combines two images into a single image by blending their color values.

Supports different image dimensions using available resizing or overlapping options.

10. Sunlight

Creates a warm, sunlight-inspired effect by adjusting the RGB color channels.

11. Rotate

Rotates the image by a selected angle:

- 90°
- 180°
- 270°

12. Edge Detection

Highlights boundaries between different regions of an image.

13. TV Effect

Creates a television-like effect using alternating darkened horizontal lines.

- Darkness factor: "0.5 – 0.7"

14. Blur

Softens the image by averaging neighboring pixel values.

Available levels:

- Light
- Medium
- Heavy

15. Oil Painting

Transforms the image into an oil-painting-like artwork by grouping pixels according to intensity.

16. Infrared

Creates a false-color effect inspired by infrared imagery by modifying RGB channels.

17. Resize

Changes the image dimensions using:

- Resize by Ratio
- Resize by Dimensions

18. Frame

Adds a decorative border around an image.

Available styles:

- Simple Frame
- Double Border
- Double Border with Corner Patterns

Frame dimensions, colors, and additional options can be customized.

19. Skew

Slants the image in a selected direction.

Available directions:

- Horizontal Skew
- Vertical Skew

Angle range: "1° – 89°"

---

🚀 Getting Started

Prerequisites

Before running the project, make sure you have:

- A C++17-compatible compiler.
- Qt Framework with Qt Widgets.
- Qt Creator or Visual Studio Code.
- MinGW 64-bit or GCC.
- Git installed.

Installation

Clone the repository:

git clone https://github.com/SarahSayed-13/Image-Processing-Project.git

Navigate to the project directory:

cd Image-Processing-Project

Open the project in Qt Creator or your configured IDE, configure the required Qt kit and compiler, then build and run the application.

---

📖 How to Use

1. Launch the application.
2. Click Open Image to select an image from your device.
3. Choose the desired filter or transformation.
4. Customize the settings if required.
5. Apply the selected filter.
6. Preview the processed image.
7. Click Save Image to save the result.
8. Continue editing or load another image.

---

💾 Saving Images

Processed images can be saved to the user's device by selecting the desired filename and destination location through the graphical interface.

---

📂 Project Structure

Image-Processing-Project/
│
├── Source Files/
│   ├── Main Application
│   ├── GUI Components
│   └── Image Processing Filters
│
├── Header Files/
│   ├── Image_Class.h
│   └── Other Headers
│
├── Resources/
│   └── Application Resources
│
├── README.md
└── Project Configuration Files

The project structure may vary depending on the implementation.

---

🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Implement your changes.
4. Commit your changes.
5. Submit a pull request.

---

👥 Team

Developed as a collaborative C++ project.

---

<p align="center">
  <b>Image Processing Project</b><br>
  Built with C++17 and Qt Widgets ❤️
</p>
