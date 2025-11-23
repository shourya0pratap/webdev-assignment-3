# Lab 3: Responsive Personal Portfolio Website

**Name:** Shourya Pratap  
**Course:** B. Tech CSE Core  
**Section:** A   
**Roll No:** 30  
**Lab Assignment:** 3

## 📝 Description
This project is a one-page responsive personal portfolio website designed to showcase my skills and projects as a Full Stack Developer. Building upon the structure from Lab 2, this version implements advanced CSS techniques including Flexbox, CSS Grid, media queries, and keyframe animations to create a polished, interactive user experience.

## ✨ Features Implemented
* **Flexbox Layout:** Used for the header navigation and hero section alignment.
* **CSS Grid:** Utilized for the "Technical Skills" section to create responsive card layouts.
* **Advanced Animations:**
    * `rainbowtext`: A continuous color-shifting animation on the hero text.
    * `fadeCycle`: A custom keyframe animation for the Projects section that creates a cross-fading slideshow effect.
* **Responsive Design:** Mobile-first approach ensuring compatibility across desktops, tablets, and mobile devices.
* **Typography:** Integrated Google Fonts ("Poppins") for a modern, clean aesthetic.

## Steps to View Responsive Behavior
To verify the responsiveness and layout adjustments, please test the following breakpoints:

1.  **Desktop View (> 1024px):**
    * Navigation links are displayed in a row on the right.
    * Hero section displays text on the left and the profile image on the right.
    * Projects are displayed with a cross-fading animation effect.

2.  **Tablet / Small Laptop View (Max-width: 1024px):**
    * Hero section spacing tightens; image size adjusts to `250px`.

3.  **Mobile View (Max-width: 768px):**
    * **Hero Section:** Flex direction switches to `column-reverse`, stacking the text above the profile image for better vertical flow.
    * **Header:** Navigation links wrap and center-align.
    * **Skills:** The grid layout adjusts to a single column for readability.

4.  **Small Mobile View (Max-width: 480px):**
    * Typography sizes (using `clamp`) and image dimensions reduce further to fit narrow viewports.

## 📁 Project Structure
* `index.html`: Main HTML5 structure containing Header, Hero, About, Skills, Projects, and Contact sections.
* `style.css`: Contains all styles, variables (`:root`), animations (`@keyframes`), and media queries.
* `README.md`: Project documentation.

## How to Run
1.  Clone this repository or download the source files.
2.  Open `index.html` in any modern web browser (Chrome, Firefox, Edge).
3.  Resize the browser window to observe the responsive breakpoints listed above.