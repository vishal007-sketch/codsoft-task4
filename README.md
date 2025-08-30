# codsoft-task4
import random

def play_game():
    print("===== Rock-Paper-Scissors Game =====")
    choices = ["rock", "paper", "scissors"]

    user_score = 0
    computer_score = 0

    while True:
        # User input
        user_choice = input("\nEnter your choice (rock/paper/scissors or quit to stop): ").lower()
        
        if user_choice == "quit":
            print("\nFinal Score:")
            print(f"You: {user_score} | Computer: {computer_score}")
            print("Thanks for playing!")
            break

        if user_choice not in choices:
            print("Invalid choice! Please choose rock, paper, or scissors.")
            continue

        # Computer selection
        computer_choice = random.choice(choices)
        print(f"Computer chose: {computer_choice}")

        # Game logic
        if user_choice == computer_choice:
            print("It's a tie!")
        elif (user_choice == "rock" and computer_choice == "scissors") or \
             (user_choice == "scissors" and computer_choice == "paper") or \
             (user_choice == "paper" and computer_choice == "rock"):
            print("You win this round!")
            user_score += 1
        else:
            print("Computer wins this round!")
            computer_score += 1

        # Display score
        print(f"Score -> You: {user_score} | Computer: {computer_score}")

        # Play again option
        again = input("Do you want to play again? (yes/no): ").lower()
        if again != "yes":
            print("\nFinal Score:")
            print(f"You: {user_score} | Computer: {computer_score}")
            print("Goodbye!")
            break

# Run the game
play_game()
