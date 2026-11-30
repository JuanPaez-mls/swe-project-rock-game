# Reflections

1. Share one aspect of building this project you found challenging and how you
   overcame it.

###One aspect of building this project is deciding which code should go into which file, because the games logic and its screen ###output are easy to mix together.

###The simplest way to make this game is to have one loop that asks for a move, picks the computers move, decides the winner, ###updates the score and prints the result all in the same place. That works,. The requirements ask you to split it into a menu ###file and a data layer, so you need to untangle each of those tasks.

###Consider play_round(). It prints the result, so it belongs in menu.py.. The question "who won?" is not about printing, so ###determine_winner() belongs in game_data.py. My rule of thumb that has helped me is this: if a function uses input() or 
###print(), it goes in the menu. If it only takes values in and returns an answer, it goes in the data layer.

###The benefit is that the data-layer functions are easy to test. You can check determine_winner('rock', 'scissors) without ###typing anything, which's why your ten tests do not need the menu at all. Imports add another difficulty. Menu.py imports ###game_data,. Game_data never imports menu. If both files imported each other, Python would raise an import error. The data ###layer should be the foundation that the menu builds on, never the reverse.

2. Share one technical concept that you gained a deeper understanding of
   through building this project. Explain that concept in simple terms and
   explain how it is used in your project.

###Separation of concerns is the idea that each part of a program should have one job, and shouldn't know how the other parts do theirs.

###In simple terms

###Think of a restaurant. The waiter talks to customers and takes orders. The chef cooks the food.
###The waiter doesn't need to know how to cook, and the chef doesn't need to talk to customers. 
###If the restaurant changes its menu layout, the kitchen doesn't change. 
###If the chef changes a recipe, the waiter's job doesn't change.

###Code works the same way. When one function takes input, makes decisions, calculates results and prints messages all at once, changing any one of those things risks breaking the others. 
###When each job lives in its own place, you can change, test or fix one part without touching the rest.

###My program uses separation of concerns by splitting the work across three files, each with one job.

###main.py only starts the program. It imports run_menu from menu.py and calls it inside the if __name__ == "__main__": guard.
###menu.py handles everything the user sees and types. It shows the menu, reads input with input(), prints warnings when the input is invalid, and displays each round's result. It never decides who wins.
###game_data.py holds the data and the rules: the stats dictionary, the random computer move, the winner logic and the win rate. It never uses input() or print().
###The clearest example is play_round() in menu.py. It calls game_data.determine_winner(player_move, computer_move), gets back "win", "loss" or "tie", and then decides how to display that answer.