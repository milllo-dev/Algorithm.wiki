# 37. Sudoku Solver

```java
class Solution {
    public void solveSudoku(char[][] board) {
        char[][] copy = new char[board.length][];

        for(int i = 0; i < board.length; i++) {
            copy[i] = board[i].clone();
        }

        backTracking(copy, 0);

        for(int i = 0; i < board.length; i++) {
            board[i] = copy[i].clone();
        }
    }

    private boolean backTracking(char[][] board, int n) {
        // 81개 격자 모두 확인
        if(n == 81) {
            return true;
        }

        int row = n / 9;
        int col = n % 9;

        // 격자가 빈 공간인 경우 다음 격자 확인
        if(board[row][col] != '.') {
            return backTracking(board, n + 1);
        } else {
            for(int i = 0; i < 9; i++) {
                char nextValue = (char)(49 + i);

                // 현재 위치에 선택한 수가 유효한지 체크
                if(!isValid(board, row, col, nextValue)) continue;

                board[row][col] = nextValue;

                if(backTracking(board, n + 1)) return true;

                // 값이 해당 위치에 맞지 않는다면 다시 빈 칸으로 변경
                board[row][col] = '.';
            }
        }

        return false;
    }

    private boolean isValid(char[][] board, int row, int col, char value) {
        // row check
        for(int i = 0; i < 9; i++) {
            if(board[i][col] == value) return false;
        }

        for(int i = 0; i < 9; i++) {
            if(board[row][i] == value) return false;
        }

        int subRow = (row / 3) * 3;
        int subCol = (col / 3) * 3;

        for(int dr = 0; dr < 3; dr++) {
            for(int dc = 0; dc < 3; dc++) {
                if(board[subRow + dr][subCol + dc] == value) return false;
            }
        }

        return true;
    }
}
```
## 문제파악
- 9x9 크기의 스도쿠 문제가 주어진다
- 빈 칸은 '.'으로 되어있고, 입력된 스도쿠의 답은 오직 하나이다
- 스도쿠는 행과 열, 그리고 3x3 크기 총 9개의 격자 내 1~9까지 수가 중복되지 않게 한 번씩 들어가야 한다

## 접근 방법
- 9x9 크기, 총 81개의 칸을 확인해보면서, 3가지 제약조건(행, 열, 3x3격자의 수 중복)을 만족하는 수를 확인한다
- `isValid()`메서드를 통해 확인하고자 하는 칸의 행과 열, 3x3 격자의 수가 알맞는 수인지 체크한다
- 3x3의 경우 0,3,6의 행이나 열의 시작 격자부터 총 9개의 격자를 확인해가며 파라미터의 수가 행, 열, 격자 내 존재하는지 체크한다
- 유효한 수라면 다음 격자를 확인하며(재귀함수 호출로 계속 깊이를 달리하며 확인한다)
- 유효한 수가 아니라면, 다시 빈 칸으로 변경한다

## 배우게 된 점
- 
