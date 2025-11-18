# PY-Rocks - The Python Rock-Paper-Scissors Game
# Author: jenny 
# Date: nov 17 
# Description: A simple Rock-Paper-Scissors game against the computer.

import random

# Step 1: Computer makes a random throw
def get_computer_throw():
    throws = ["rock", "paper", "scissors"]
    return random.choice(throws)

# Step 2: Get the user's throw and validate it
def get_user_throw():
    while True:
        user_input = input("What is your throw? (r/p/s): ").lower()
        if user_input == "r":
            return "rock"
        elif user_input == "p":
            return "paper"
        elif user_input == "s":
            return "scissors"
        else:
            print("Invalid input. Please enter r, p, or s.")

# Step 3: Compare user and computer throws
def compare_throws(user_throw, computer_throw):
    if user_throw == computer_throw:
        return "tie"
    elif (user_throw == "rock" and computer_throw == "scissors") or \
         (user_throw == "scissors" and computer_throw == "paper") or \
         (user_throw == "paper" and computer_throw == "rock"):
        return "win"
    else:
        return "lose"

# Step 4: Play one round
def play_one_round():
    print("---------------------------------")
    user_throw = get_user_throw()
    computer_throw = get_computer_throw()

    print(f"You threw: {user_throw.upper()}")
    print(f"Computer threw: {computer_throw.upper()}")

    result = compare_throws(user_throw, computer_throw)

    if result == "win":
        print("You WIN!")
    elif result == "lose":
        print("You LOSE.")
    else:
        print("It's a TIE.")

    print("---------------------------------")
    return result

# Step 5: Ask if the user wants to play again
def play_again():
    choice = input("Do you want to play again? (yes/no): ").lower()
    print("---------------------------------")
    return choice == "yes"

# Step 6: Play multiple rounds and keep score
def play_game():
    games_played = 0
    user_wins = 0
    computer_wins = 0

    while True:
        result = play_one_round()
        games_played += 1

        if result == "win":
            user_wins += 1
        elif result == "lose":
            computer_wins += 1

        if not play_again():
            break

    finish_game(games_played, user_wins, computer_wins)

# Step 7: Start and finish helper functions
def start_game():
    print("-- Welcome to PY-Rocks ---")
    print("---------------------------------")
    print("This is a simple Rock-Paper-Scissors game.")
    print("Try to beat the computer!")
    print("---------------------------------")

def finish_game(games_played, user_wins, computer_wins):
    print(f"You played {games_played} rounds.")
    print(f"You won {user_wins} time(s).")
    print(f"The computer won {computer_wins} time(s).")
    print("Thanks for playing PY-Rocks!")

# Step 8: Main program
def main():
    start_game()
    play_game()

# Run the program
if __name__ == "__main__":
    main()
