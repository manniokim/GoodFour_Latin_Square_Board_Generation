# GoodFour - Latin Square Board Generation

This repository showcases the board generation logic for **GoodFour**, a word-grouping puzzle. The algorithm uses a Latin Square to ensure that words from the four hidden categories are distributed across the 4x4 grid in a balanced and non-predictable way.

## What is a Latin Square?

A Latin Square is a grid where each symbol appears exactly once in each row and each column. In the context of GoodFour, the "symbols" are the four word categories. Using this method prevents accidental clustering of categories, which could make the puzzle either too easy or unintentionally misleading.

For example, it prevents a row from containing three words from one category, which would be a major giveaway.

## The Algorithm

The board generation process is designed to produce a high-quality, randomized grid every time. It follows these key steps:

1.  **Generate a Base Latin Square**: A standard 4x4 Latin Square is created based on a shuffled array of category indices.
2.  **Randomize Rows and Columns**: To break any predictable patterns from the base generation, the rows and columns of the square are randomly shuffled.
3.  **Perform Sanity Checks**: The algorithm then checks the resulting square for common "giveaway" patterns that could make the puzzle too simple. These include:
    *   **Diagonal Groups**: Ensures that neither of the two main diagonals consists of words from only one category.
    *   **Middle Column Giveaways**: Checks that the two middle columns do not form obvious vertical pairs all the way down.
4.  **Re-generate if Needed**: If any of the sanity checks fail, the entire process is repeated within a `do...while` loop until a valid, high-quality board is generated.
5.  **Populate the Grid**: The final, validated Latin Square is used as a map to place the 16 words onto the game board, ensuring a fair distribution.

### Code Highlight: Board Generation and Validation

The core of the logic is a `do...while` loop that continues to generate and shuffle squares until one passes the critical validation checks. This guarantees that only fair and well-structured boards are presented to the player.

```javascript
/**
 * Generates a randomized 4x4 Latin Square for the GoodFour game board,
 * ensuring it passes validation checks for fairness.
 */
function generateValidBoardLayout() {
    let latinSquare;
    const n = 4;

    const allElementsEqual = arr => arr.every(v => v === arr);

    // Condition to check for a full group on a main diagonal
    const hasDiagonalGroup = (matrix) => {
        const mainDiagonal = [];
        const antiDiagonal = [];
        for (let i = 0; i < n; i++) {
            mainDiagonal.push(matrix[i][i]);
            antiDiagonal.push(matrix[i][n - 1 - i]);
        }
        return allElementsEqual(mainDiagonal) || allElementsEqual(antiDiagonal);
    };
    
    // Condition to check for giveaway patterns in middle columns
    const hasMiddleColumnGiveaway = (matrix) => {
        for (let i = 0; i < n; i++) {
            if (matrix[i] !== matrix[i]) return false;
        }
        return true;
    };

    // Loop until a valid square is generated
    do {
        // 1. Create a base array of category indices and shuffle it
        latinSquare = Array(n).fill(null).map(() => Array(n).fill(null));
        let base = Array.from({ length: n }, (_, i) => i); //
        for (let i = base.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [base[i], base[j]] = [base[j], base[i]];
        }
        
        // 2. Populate the square based on the shuffled array
        for (let i = 0; i < n; i++) {
            for (let j = 0; j < n; j++) {
                latinSquare[i][j] = base[(j + i) % n];
            }
        }

        // 3. Shuffle the rows of the generated square
        for (let i = latinSquare.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [latinSquare[i], latinSquare[j]] = [latinSquare[j], latinSquare[i]];
        }
        
        // 4. Transpose, shuffle columns, then transpose back
        const transpose = m => m.map((_, i) => m.map(row => row[i]));
        let transposed = transpose(latinSquare);
        for (let i = transposed.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [transposed[i], transposed[j]] = [transposed[j], transposed[i]];
        }
        latinSquare = transpose(transposed);

    } while (hasDiagonalGroup(latinSquare) || hasMiddleColumnGiveaway(latinSquare));

    // The 'latinSquare' is now validated and ready to be used.
    return latinSquare;
}




Technologies Used
JavaScript (ES6): The entire algorithm is written in modern JavaScript, focusing on array manipulation and randomization logic.
