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
