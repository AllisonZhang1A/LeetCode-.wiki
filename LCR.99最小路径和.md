# 思路：动态规划。创建一个同样大小的dp[][]

● 创建一个同样大小的DP表格，DP表格中的每个格子dp[i][j]表示从左上角走到(i, j)格子的最小路径和。
● 对于grid中的每一个格子，你可以从上面走下来或者从左边走过来。因此，dp[i][j]应该是grid[i][j]加上从上面走下来的最小路径和dp[i-1][j]和从左边走过来的最小路径和dp[i][j-1]中的最小值。
● 对于第一行和第一列，由于只能从左边和上边走过来，因此它们的最小路径和分别是它们之前所有格子的和。

![]( https://cdn.nlark.com/yuque/0/2024/png/39021786/1710514651299-6639edbc-cb5e-4f47-8f0b-4f3c804027e0.png?x-oss-process=image%2Fformat%2Cwebp)

![](https://cdn.nlark.com/yuque/0/2024/png/39021786/1710514845749-7cbf393b-8ddd-43d4-9419-6cbb56137600.png?x-oss-process=image%2Fformat%2Cwebp)

![](https://cdn.nlark.com/yuque/0/2024/png/39021786/1710514954030-b43046b9-c660-409c-8bde-56f1fa8c50d3.png?x-oss-process=image%2Fformat%2Cwebp)
![](https://cdn.nlark.com/yuque/0/2024/png/39021786/1710514985367-4c4457af-cf12-4659-9f8d-aa885b98fdc5.png?x-oss-process=image%2Fformat%2Cwebp)
![](https://cdn.nlark.com/yuque/0/2024/png/39021786/1710515033623-235545e4-d841-43ac-949c-175ecac2c05c.png?x-oss-process=image%2Fformat%2Cwebp)

