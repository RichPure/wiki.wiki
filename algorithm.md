[必看](https://labuladong.gitbook.io/algo/)
## 1. 数组相关
* [双指针](https://leetcode-cn.com/problems/3sum/solution/san-shu-zhi-he-by-leetcode-solution/)：当我们需要枚举数组中的两个元素时，如果我们发现随着第一个元素的递增，第二个元素是递减的，那么就可以使用双指针的方法，将枚举的时间复杂度从 O(N^2)减少至 O(N)
* 数组排序：sort(v.begin(), v.end())
* 矩阵转置
```
for ( int i = 0; i < n; i++ )
{
    for ( int j = i; j < n; j++ )
    {
        int tmp = matrix[j][i];
        matrix[j][i] = matrix[i][j];
        matrix[i][j] = tmp;
    }
}
```
## 2. 动态规划
* [滚动数组思想](https://leetcode-cn.com/problems/unique-paths-ii/solution/bu-tong-lu-jing-ii-by-leetcode-solution-2/)是一种常见的动态规划优化方法，以二维坐标作为状态，大多数都可以使用滚动数组进行优化
