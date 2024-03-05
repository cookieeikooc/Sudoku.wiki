# Generate Sudoku Template with the Possibility of Multiple Answers
This page will show you functions that generate template with the possibility of multiple answers, and the algorithm detail of the functions.

## Code
Functions that generate Sudoku template are:
```
bool row_check(int rowc, char value);
bool column_check(int columnc, char value);
bool box_check(int rowbc, int columnbc, char value);
void dia_box_fill();
bool remain_fill(int i, int j);
void value_remove();
void get_matrix();
```
Note that the statement _if(multi_off || (empty_line_check() && empty_pair_check()))_ in function _get_matrix()_ would exclude template with multiple answers, check more information in the page [Exclude Multiple Answers](https://github.com/cookieeikooc/Sudoku/wiki/Exclude-Multiple-Answers)

The algorithm and variables explain is down below

## Details
