一般说来，动态规划的求解过程由下面三个阶段组成：
- 划分子问题：将原问题分解成若干个子问题，每个子问题对应决策过程的一个阶段，并且子问题之间具有重叠关系
- 确定动态规划函数：根据子问题之间的重叠关系找到子问题满足的递推关系式，这是动态规划法的关键
- 填写表格：设计表格，以自底向上的方式计算各个子问题的解并填表，实现动态规划过程
## problem
* [Regular Expression Matching](https://github.com/XZZong/leetcode/tree/master/Expression%20Matching)  
    s="aa" p="a" flase; s="aaa" p="a\*" true; s="ac" p="a\*b\*c" true  