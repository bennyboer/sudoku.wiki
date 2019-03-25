One easy way is to use the `backtracking` solver algorithm which will use random values for each cell.

```go
backtrackingSolver := backtracking.Solver{CellChooserType: strategy.Linear}
randomSudoku := model.EmptySudoku()
_, _ = backtrackingSolver.Solve(randomSudoku)

// randomSudoku should not be filled randomly!
```