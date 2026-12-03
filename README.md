# EXPERIMENT 7: IMPLEMENT ALPHA-BETA PRUNING OF MINIMAX SEARCH ALGORITHM FOR A SIMPLE TIC-TAC-TOE GAME

**Name:** SANJAY A
**Register Number:** 212225040367

## AIM

To implement Alpha-Beta Pruning of the Minimax Search Algorithm for a simple Tic-Tac-Toe game using Python 3.

## GOALS OF ALPHA-BETA PRUNING IN MINIMAX SEARCH ALGORITHM

1. To improve the decision-making efficiency of the computer player by reducing the number of evaluated nodes in the game tree.
2. To implement a Tic-Tac-Toe game incorporating Alpha-Beta Pruning and the Minimax Algorithm using Python.

## IMPLEMENTATION

The project involves developing a Tic-Tac-Toe game that incorporates Alpha-Beta Pruning with the Minimax Algorithm.

Using this algorithm, the computer player analyzes the current game state, evaluates possible moves, and selects the optimal action based on the anticipated outcomes.

## THE MINIMAX ALGORITHM

The Minimax Algorithm recursively evaluates all possible moves and their potential outcomes, creating a game tree. It helps the computer select the best possible move by considering the opponent's responses.

The maximizing player tries to obtain the highest score, while the minimizing player tries to obtain the lowest score.

## ALPHA-BETA PRUNING

The Alpha-Beta (α-β) algorithm is an improved version of the Minimax Algorithm.

It stops evaluating a move when it determines that the move is worse than a previously examined move. Such moves do not need to be evaluated further.

When added to a simple Minimax Algorithm, Alpha-Beta Pruning produces the same optimal result while cutting off certain branches that cannot affect the final decision. This dramatically improves the algorithm's efficiency.

- **Alpha (α):** The best value that the maximizing player can guarantee so far.
- **Beta (β):** The best value that the minimizing player can guarantee so far.
- **Pruning:** Stops exploring branches when α is greater than or equal to β.

## ALGORITHM

1. Start the Tic-Tac-Toe game with an empty board.
2. Define the Minimax function with Alpha and Beta values.
3. Check whether the current game state is a terminal state.
4. If X wins, return +10.
5. If O wins, return -10.
6. If the game ends in a draw, return 0.
7. If it is the maximizing player's turn:
   - Initialize the best score to negative infinity.
   - Generate all possible moves.
   - Apply each move and recursively call Minimax.
   - Update the best score and Alpha value.
   - If Alpha is greater than or equal to Beta, prune the remaining branches.
8. If it is the minimizing player's turn:
   - Initialize the best score to positive infinity.
   - Generate all possible moves.
   - Apply each move and recursively call Minimax.
   - Update the best score and Beta value.
   - If Alpha is greater than or equal to Beta, prune the remaining branches.
9. Select the best move for the computer.
10. Repeat until the game ends.

## PROGRAM

```python
# Alpha-Beta Pruning of Minimax Algorithm
# Tic-Tac-Toe Game

def print_board(board):
    for i in range(0, 9, 3):
        print(" | ".join(board[i:i+3]))
        if i < 6:
            print("---------")

def check_winner(board):
    win_positions = [
        (0, 1, 2), (3, 4, 5), (6, 7, 8),
        (0, 3, 6), (1, 4, 7), (2, 5, 8),
        (0, 4, 8), (2, 4, 6)
    ]

    for a, b, c in win_positions:
        if board[a] == board[b] == board[c] and board[a] != " ":
            return board[a]

    return None

def minimax(board, is_maximizing, alpha, beta):
    winner = check_winner(board)

    if winner == "X":
        return 10
    elif winner == "O":
        return -10
    elif " " not in board:
        return 0

    if is_maximizing:
        best_score = -float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "X"

                score = minimax(
                    board, False, alpha, beta
                )

                board[i] = " "

                best_score = max(best_score, score)
                alpha = max(alpha, best_score)

                if beta <= alpha:
                    break

        return best_score

    else:
        best_score = float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "O"

                score = minimax(
                    board, True, alpha, beta
                )

                board[i] = " "

                best_score = min(best_score, score)
                beta = min(beta, best_score)

                if beta <= alpha:
                    break

        return best_score

def find_best_move(board):
    best_score = -float("inf")
    best_move = -1

    alpha = -float("inf")
    beta = float("inf")

    for i in range(9):
        if board[i] == " ":
            board[i] = "X"

            score = minimax(
                board, False, alpha, beta
            )

            board[i] = " "

            if score > best_score:
                best_score = score
                best_move = i

            alpha = max(alpha, best_score)

    return best_move

# Main program
board = [" "] * 9

print("TIC-TAC-TOE GAME")
print("Positions are numbered from 1 to 9.")

print_board([str(i) for i in range(1, 10)])

while True:
    try:
        move = int(input("Enter your move (O) (1-9): ")) - 1

        if move < 0 or move > 8 or board[move] != " ":
            print("Invalid move! Try again.")
            continue

        board[move] = "O"

        print("\nCurrent Board:")
        print_board(board)

        if check_winner(board) == "O":
            print("You win!")
            break

        if " " not in board:
            print("Game Draw!")
            break

        computer_move = find_best_move(board)
        board[computer_move] = "X"

        print("\nComputer's Move (X):")
        print_board(board)

        if check_winner(board) == "X":
            print("Computer wins!")
            break

        if " " not in board:
            print("Game Draw!")
            break

    except ValueError:
        print("Please enter a valid number.")
```

---

## SAMPLE INPUT AND OUTPUT

### ORIGINAL SAMPLE OUTPUT

**Original Sample Images:**

![Original Sample Output 1](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8d5e329a-9aff-41a6-bcf0-46efa10e1b92)

![Original Sample Output 2](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/438b242d-54ba-443e-b040-a936e6ae3b55)

![Original Sample Output 3](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/99a33390-fa11-4ade-a19f-e93bcd7aaec9)

![Original Sample Output 4](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/440797bd-53cb-49c1-b18d-89776864c3e7)

![Original Sample Output 5](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/81575a16-26b2-46f1-a8ac-27c9ed0a0fe5)

---

## YOUR INPUT

The program accepts your moves during the game.

```text
Enter your move (O) (1-9): 1
Enter your move (O) (1-9): 5
Enter your move (O) (1-9): 9
```

## YOUR OUTPUT

The computer automatically selects its moves using the Minimax Algorithm with Alpha-Beta Pruning.

```text
TIC-TAC-TOE GAME
Positions are numbered from 1 to 9.

1 | 2 | 3
---------
4 | 5 | 6
---------
7 | 8 | 9

Enter your move (O) (1-9): 1

Current Board:
O |   |  
---------
  |   |  
---------
  |   |  

Computer's Move (X):
O |   |  
---------
  | X |  
---------
  |   |  

Enter your move (O) (1-9): 5
Invalid move! Try again.
```

**Note:** The above is an illustrative interaction. The computer plays as X, and the user plays as O. The computer automatically calculates its moves using Alpha-Beta Pruning. Actual moves and results depend on the user's inputs.

---

## RESULT

Thus, Alpha-Beta Pruning of the Minimax Search Algorithm for a simple Tic-Tac-Toe game was successfully implemented using Python 3. The computer selects optimal moves while reducing unnecessary node evaluations through Alpha-Beta Pruning.
