# Tucheze Adventure Game

## Description

Tucheze Adventure Game is a simple Python text-based game where the player chooses a location to explore. The player can select between a **forest**, **cave**, or **beach**, and the game responds with a message based on the selected location.

The word **"Tucheze"** means **"Let's play"** in Swahili.

## How the Game Works

1. The game welcomes the player.
2. The player is asked to choose a location:

   * forest
   * cave
   * beach
3. The program checks the player's choice using conditional statements.
4. A message is displayed depending on the selected location.
5. If the player enters an invalid option, the program asks them to choose a valid location.

## Code

```python
print("Welcome to Tucheze")

# choose location
choice = input("where do you want to go? (forest, cave, beach): ")

# check player's choice
if choice == "forest":
    print("karibu to the forest")

elif choice == "cave":
    print("karibu to the cave")

elif choice == "beach":
    print("karibu to the beach")

else:
    print("invalid choice, Please choose forest, cave or beach")
```

## Requirements

* Python 3 installed on your computer

## How to Run the Game

1. Save the file as `index.py`
2. Open your terminal or command prompt
3. Navigate to the folder containing the file
4. Run the following command:

```
python index.py
```

## Example

```
Welcome to Tucheze
where do you want to go? (forest, cave, beach): forest
karibu to the forest
```

## Concepts Used

* Python `print()` function
* Python `input()` function
* Conditional statements (`if`, `elif`, `else`)

## Author

Gregory Kipchumba
