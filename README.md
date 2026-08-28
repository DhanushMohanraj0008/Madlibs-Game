🧩 Madlibs Game
🎮 Overview
Madlibs Game is a fun and interactive word game built with Python. The idea is simple — you create a hilarious or unexpected story by filling in the blanks with random words. Each playthrough gives you a unique story based on your imagination!

🧠 How It Works
The game asks you to enter different types of words — adjectives, nouns, and verbs — and then uses them to generate a short, quirky story.

Here’s a quick example of how the game runs:

python
adjective1 = str(input("Enter an adjective (description): "))
noun1 = str(input("Enter a noun (person, place or thing): "))
adjective2 = str(input("Enter an adjective (description): "))
verb1 = input("Enter a verb ending with 'ing': ")
adjective3 = str(input("Enter an adjective (description): "))

print(f"Today I went to a {adjective1} zoo.")
print(f"In an exhibit, I saw a {noun1}.")
print(f"{noun1} was {adjective2} and {verb1}.")
print(f"I was {adjective3}.")
Each time you play, the story changes depending on your word choices — making it endlessly entertaining!

🚀 Getting Started
Clone the repository:

bash
git clone https://github.com/DhanushMohanraj0008/Madlibs-Game.git
Navigate to the project folder:

bash
cd Madlibs-Game
Run the game:

bash
python "Madlibs game.py"
🧩 Example Output
Code
Enter an adjective (description): funny
Enter a noun (person, place or thing): monkey
Enter an adjective (description): loud
Enter a verb ending with 'ing': dancing
Enter an adjective (description): amazed

Today I went to a funny zoo.
In an exhibit, I saw a monkey.
Monkey was loud and dancing.
I was amazed.
💡 Future Ideas
Add multiple story templates

Include random word generation

Create a GUI version using Tkinter or PyQt

👤 Author
Dhanush Mohanraj  
GitHub: DhanushMohanraj0008
