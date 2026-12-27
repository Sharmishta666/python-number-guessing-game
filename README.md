# python-number-guessing-game
My first python project-Number guessing game
import random
number=random.randint(1,100)
attempts=0
print("Welcome to Number Guessing Game")
while True:
    guess=int(input("guess a number beyween 1 and 100:"))
    attempts=attempts+1
    if guess==number:
        print("Congratulations!You guessed corectly")
        print("In attempts ",attempts)
    elif guess<number:
        print("Too low!Try again")
    else:
        print("Too high:Try again")
