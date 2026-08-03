# Fruit Chain Game

This folder contains a Jupyter Notebook script for the "Fruit Chain Game", an interactive web-based word game.

---

## How to Play

* You must enter a fruit name to begin the game.


* Each subsequent fruit you enter must start with the **last letter** of the previously played fruit.


* You will play against a computer opponent that will automatically reply with a valid fruit.


* The game is over if you enter an invalid fruit name that is not in the internal dictionary.


* The game is over if you enter a fruit that has already been used in the current game.


* The game is over if your fruit does not start with the correct current letter.


* You win the game if the computer cannot find a valid fruit starting with the required letter.



---

## Features & Tech Stack

* **UI Framework:** The interface is built using the `gradio` Python library.


* **Live Game Tracking:** The user interface includes text boxes that actively display the "Game Status", a list of "Used Fruits", and the "Current Letter" required for the next turn.


* **Controls:** The interface features interactive "Submit" and "Reset Game" buttons.


* **Extensive Dataset:** The game validates inputs using a built-in dictionary mapping alphabet letters (A-Z) to extensive lists of fruit names.


* **Randomized Opponent:** The computer's responses are powered by the `random` library to select a valid fruit from the available options.



---

## Setup & Execution

To run this game locally, you will need to install the required dependency.

```bash
# Install the Gradio library
pip install gradio

```

Once installed, simply execute the cells in the Jupyter Notebook. The script is configured with `inbrowser=True`, meaning it will automatically open the game in your local web browser upon execution. It is also configured with `share=True`, which will generate a temporary public URL (valid for 72 hours) that you can use to share the game with others.