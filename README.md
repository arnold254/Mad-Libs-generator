
print("===== MAD LIBS GENERATOR =====")

# Ask the user for words
name = input("Enter a name: ")
noun = input("Enter a noun: ")
adjective = input("Enter an adjective: ")
verb = input("Enter a verb: ")
animal = input("Enter an animal: ")
place = input("Enter a place: ")

# Generate the story
story = f"""
One day, {name} went to {place}.
Suddenly, a {adjective} {animal} appeared!
The {animal} picked up a {noun}
and started to {verb} in the street.

Everyone was shocked, but {name}
thought it was the funniest thing ever!
"""

# Display the story
print("\n===== YOUR FUNNY STORY =====")
print(story)
