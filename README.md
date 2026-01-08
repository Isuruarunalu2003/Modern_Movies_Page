# Movie Landing Page

![Banner](banner.png)

A responsive and animated movie landing page featuring a dynamic carousel slider. This project demonstrates advanced CSS animations, glassmorphism effects, and interactive navigation.

## Features

*   **Dynamic Carousel:** Smooth transitions between movie slides with synchronized thumbnail updates.
*   **Advanced Animations:**
    *   Text reveal animations using keyframes.
    *   Image zoom and slide effects during transitions.
    *   "Running time" progress bar animation.
*   **Interactive UI:**
    *   Next/Previous navigation buttons.
    *   Thumbnail preview list that updates with the main slider.
    *   Hover effects on navigation links and action buttons.
*   **Video Integration:** Embedded video player containers for movie trailers.
*   **Responsive Design:** Fully responsive layout that adapts to mobile devices (max-width: 678px).
*   **Modern Styling:** Uses `backdrop-filter` for glassmorphism effects on the header and thumbnails.

## Technologies Used

*   **HTML5:** Semantic structure.
*   **CSS3:** Flexbox, CSS Variables, Keyframe Animations, Media Queries.
*   **JavaScript:** Logic for carousel navigation and slider mechanics (linked as `app.js`).

## Code Snippet

Here is a simple example of the event listener used for the slider:

```javascript
let nextDom = document.getElementById('next');

nextDom.onclick = function(){
    showSlider('next');    
}
```

## Setup and Usage

1.  Download the project files.
2.  Ensure the folder structure includes the `image` and `video` directories with the necessary assets.
3.  Open `index.html` in any modern web browser to view the page.

## Folder Structure

```text
/movie page
├── index.html      # Main HTML structure
├── style.css       # Styling and animations
├── app.js          # Carousel logic
├── image/          # Folder for movie posters and thumbnails (1.png, 2.png, etc.)
└── video/          # Folder for trailer videos
```

## Customization

To add new movies to the carousel:
1.  **Main Slide:** Add a new `<div class="item">` inside the `.list` container in `index.html` with the movie image and details.
2.  **Thumbnail:** Add a corresponding `<div class="item">` inside the `.thumbnail` container.
3.  **Assets:** Ensure the referenced images and videos exist in their respective folders.

## License

This project is for educational and demonstration purposes.