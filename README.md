# Aventura UVG

This project is a simple interactive story inspired by classic
"Choose Your Own Adventure" (COYA) games.

The story follows a university student during a normal day and
allows the user to make decisions that affect the final outcome.

This project was developed using **only HTML**, without any CSS
or JavaScript, as required by the laboratory instructions.



## Project Structure

The project is divided into multiple folders to organize the story
and follow best practices.

- start/ 
  Contains the entry point of the game (`index.html`).

- path1/ and path2/
  Contain the different decision paths of the story.

- endings/
  Contains the three main endings of the game:
  - Good ending
  - Neutral ending
  - Bad ending

- images/ 
  Contains the images used in the story.

The project contains **more than 11 HTML files**, each one representing
a different part of the story.

---

## How the Game Works

Each HTML page presents a situation and at least two decisions.
The decisions are implemented using standard HTML links (`<a>` tags).

Each decision leads to a completely different HTML page, creating
multiple paths and outcomes.

The game has three clearly defined endings:
- Good Ending
- Neutral Ending
- Bad Ending

---

## How to Run the Project

This project is designed to be served using **NGINX**.

### Steps:

1. Copy the project files into the NGINX web directory:
   /var/www/html/adventure

2. Make sure the files have read permissions.

3. Open a web browser and navigate to:

http://localhost/adventure/start/index.html 




![alt text](image.png)

![alt text](image-1.png)

# Aventura UVG – Web Laboratory

 Project Description

This project consists of two main parts:

1. **Interactive Story (Choose Your Own Adventure style)**
2. **Website Ricing using Stylus (Instagram – iOS 16 Liquid Glass Mode)**

The interactive story follows a university student throughout a normal day,
where each decision affects the final outcome.

The ricing component customizes Instagram using CSS to create an
iOS 16 inspired Liquid Glass design.

This project was developed using **only HTML and CSS**, without any JavaScript,
as required by the laboratory instructions.

---

 Part 1 – Interactive Story

## 🎮 Concept

The story is inspired by classic "Choose Your Own Adventure" games.
Each HTML page represents a scenario, and every decision leads
to a different path and ending.

The story includes:

- Breakfast decisions
- Commute decisions (Waze or traffic)
- Class behavior (focus or play Terraria)
- Three different endings:
  - Good Ending
  - Neutral Ending
  - Bad Ending

---

 Design

The design follows a modern dark theme inspired by
glassmorphism and iOS aesthetics:

- Gradient dark background
- Glow effects
- Liquid glass cards
- Animated hover effects
- Styled buttons
- Image elevation effects
- Smooth fade-in animations

No inline CSS was used.
All styling is contained inside the `/css` directory.

---

Part 2 – Instagram Ricing (iOS 16 Liquid Glass)

## Theme Concept

Instagram was redesigned using Stylus with:

- Custom wallpaper background
- Dark overlay with blur
- Liquid glass post cards
- Rounded UI elements
- iOS-style blue glow buttons
- Story separation capsules
- Modern glassmorphism layout

The style simulates an **iOS 16 Dark Mode Liquid Glass interface**.

The CSS used in Stylus is also stored inside:
