---
title: 11 月 LeetCode 刷题笔记
date: 2026-12-03 12:30:00
tags:
  - leetcode
  - 算法
categories:
  - leetcode 刷题笔记
description: 2026 年 11 月的 leetcode 刷题笔记
---
# 11 月 LeetCode 刷题笔记

## 并查集

并查集是一种用于处理**两个集合的合并**以及**判断两个元素是否属于同一集合**的数据结构。

并查集通常用一组树来表示各个集合。用数组 `parent[]` 记录父节点，其中 `parent[i]` 表示元素 `i` 的父节点。

最开始，每个元素的父节点都是它自己，即 `parent[i] = i`。

判断两个元素 `x` 和 `y` 是否属于同一集合时，分别沿着 `parent[]` 找到它们的**根节点**，即满足 `parent[i] = i` 的节点。如果根节点相同，两个元素就属于同一集合。

如果要合并元素 `x` 和 `y` 所在的两个集合，只需要先找到它们各自的根节点，然后**将其中一个根节点挂到另一个根节点下**即可。

并查集有两种常见的优化方法。

- **路径压缩**是在找到根节点 `p` 后，将查找路径上的节点直接指向 `p`，缩短后续查找的路径。
- **按秩合并**是在合并两个集合时，将秩较小的树挂到秩较大的树下，控制树的高度。

### 例题：冗余连接

来源:[684 冗余连接](https://leetcode.cn/problems/redundant-connection/)

> 在一棵树中加入一条无向边得到一个图，其中 `edges[i] = [ui, vi]` 表示节点 `ui` 和 `vi` 之间有一条边。删除一条边，使剩下的边构成一棵树。如果有多个答案，返回在 `edges` 中最后出现的那条边。

有 $n$ 个节点的树原本有 $n - 1$ 条边，加入一条边后共有 $n$ 条边，因此 `n = edges.length`。

新增的边会形成一个环，删掉环中的任意一条边就能恢复成树。

用 `parent[]` 来维护每个节点的父节点，初始时每个节点的父节点都是它自己，即 `parent[i] = i`。

遍历 `edges`，对每条边 `edges[i] = [v1, v2]`，**判断 `v1` 和 `v2` 是否属于同一集合**。

- 如果是，当前边会形成环，且是**环中最后出现的边**，直接返回 `edges[i]`。
- 如果不是，则将 `v1` 和 `v2` 所在的两个集合合并。

```java
public int[] findRedundantConnection(int[][] edges) {
    int n = edges.length;
    int[] parent = new int[n];
    for (int i = 0; i < n; i++)
        parent[i] = i;
    for (int i = 0; i < n; i++) {
        int v1 = edges[i][0] - 1;
        int v2 = edges[i][1] - 1;
        // 找到各自的根节点
        int p1 = find(parent, v1);
        int p2 = find(parent, v2);
        if (p1 == p2) {
            return edges[i];
        }
        // 将 p2 挂到 p1 下，并让 v1 和 v2 直接指向 p1
        parent[v1] = p1;
        parent[v2] = p1;
        parent[p2] = p1;
    }
    return edges[0];
}

public int find(int[] parent, int index) {
    if (parent[index] == index)
        return index;
    return find(parent, parent[index]);
}
```

#### 扩展：冗余连接 II

来源:[685 冗余连接 II](https://leetcode.cn/problems/redundant-connection-ii/)

这是上一题的有向图版本。新增一条边后，需要关注两个现象。

- 忽略边的方向时，新增的边一定会形成环。
- 如果新增的边指向非根节点，该节点就会有**两条入边**。

遍历 `edges` 时，用 `violate` 记录导致入边冲突的边，用 `circle` 记录使环闭合的边，并**暂时跳过这些边**。

如果只记录到其中一种边，直接返回该边。如果两种都记录到了，要删除的边**既是冲突节点的入边，也在环上**。`circle` 具体是哪一条边取决于 `edges` 的顺序。

先把 `circle` 加回去，再从冲突节点沿父节点向上查找。如果在 `n` 步内回到出发点，就返回此时指向该节点的入边。否则返回 `violate`。

```java
public int[] findRedundantDirectedConnection(int[][] edges) {
    int n = edges.length;
    int[] parent = new int[n];
    int[] circle = null;
    int[] violate = null;
    for (int i = 0; i < n; i++) {
        parent[i] = i;
    }
    for (int i = 0; i < n; i++) {
        int v1 = edges[i][0] - 1;
        int v2 = edges[i][1] - 1;
        // v1 -> v2
        int p1 = find(parent, v1);
        int p2 = find(parent, v2);
        int flag = 0;
        if (v2 != p2) {
            violate = edges[i];
            flag = 1;
        }
        if (p1 == p2) {
            circle = edges[i];
            flag = 1;
        }
        if (flag == 0) {
            parent[v2] = v1;
        }
    }
    if (circle == null)
        return violate;
    if (violate == null)
        return circle;
    // 加回成环的边，检查入边冲突的节点是否在环上
    parent[circle[1] - 1] = circle[0] - 1;
    int start = violate[1] - 1;
    int index = start;
    for (int i = 0; i < n; i++) {
        if (parent[index] == start) {
            violate[0] = parent[start] + 1;
            break;
        }
        index = parent[index];
    }
    return violate;
}

public int find(int[] parent, int index) {
    if (parent[index] == index)
        return index;
    return find(parent, parent[index]);
}
```

## 单调栈

单调栈中的元素按**单调递增**或**单调递减**的顺序排列。

单调栈一般用于解决**下一个更大/更小元素**的问题。

求下一个更大元素时，可以维护一个单调递减栈。遍历数组，如果当前元素比栈顶元素大，它就是栈顶元素的**下一个更大元素**。**不断弹出比当前元素小的栈顶元素**，再将当前元素入栈。

### 例题：每日温度

来源:[739 每日温度](https://leetcode.cn/problems/daily-temperatures/)

> 数组 `temperatures` 记录每天的温度。请返回数组 `ans`，其中 `ans[i]` 表示从第 `i` 天开始，还要等多少天才会遇到更高的温度。如果之后没有更高的温度，则 `ans[i] = 0`。

找到下一个更高的温度后，**两个下标之差**就是要等的天数。

单调栈 `stack` 中存的是**下标**，对应的温度从栈底到栈顶**非递增**。

```java
public int[] dailyTemperatures(int[] temperatures) {
    Deque<Integer> stack = new ArrayDeque<Integer>();
    int[] ans = new int[temperatures.length];
    for (int i = 0; i < temperatures.length; i++) {
        int today = temperatures[i];
        while (!stack.isEmpty() && today > temperatures[stack.peek()]) {
            int index = stack.pop();
            ans[index] = i - index;
        }
        stack.push(i);
    }
    return ans;
}
```

## 回文子串

找出一个字符串中的所有回文子串，可以先枚举子串，再逐一判断是否回文，时间复杂度为 $O(n^3)$。使用**中心扩展法**可以将时间复杂度降到 $O(n^2)$。

中心扩展法枚举所有可能的回文中心。**单个字符**可以作为奇数长度回文串的中心，共 $n$ 个。**相邻两个字符之间的空隙**可以作为偶数长度回文串的中心，共 $n - 1$ 个。

让 `i` 从 0 遍历到 $2n - 2$，每次**以 `i / 2` 和 `(i + 1) / 2` 为左右起点**（除法取整数部分），向两侧扩展，直到越界或两侧字符不同。

### 例题：回文子串

来源:[647 回文子串](https://leetcode.cn/problems/palindromic-substrings/)

> 给你一个字符串 `s`，请你统计并返回这个字符串中回文子串的数目。

```java
public int countSubstrings(String s) {
    int ans = 0;
    for (int i = 0; i < 2 * s.length() - 1; i++) {
        int left = i / 2;
        int right = (i + 1) / 2;
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            ans++;
            left--;
            right++;
        }
    }
    return ans;
}
```

## 动态规划

### 序列 DP

这类题目通常给定两个序列，求它们的最长公共子序列、编辑距离等。

通常用二维数组 `dp` 保存状态。如果状态**按前缀定义**，`dp[i][j]` 就对应序列 `A` 的前 `i` 个元素和序列 `B` 的前 `j` 个元素。推导转移时，可以从两个前缀的末尾元素 `A[i - 1]` 和 `B[j - 1]` 入手。

具体的状态定义、转移方程和遍历顺序需要根据题目确定。

#### 例 1：最长公共子序列

来源:[1143 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/)

> 给定两个字符串 `text1` 和 `text2`，求它们的最长公共子序列长度。

定义 `dp[i][j]` 表示只考虑 **`text1` 的前 `i` 个字符和 `text2` 的前 `j` 个字符**时，它们的最长公共子序列的长度。

如果 `text1[i - 1] == text2[j - 1]`，就可以把这个字符接到两个更短前缀的最长公共子序列末尾，得到 **`dp[i][j] = dp[i - 1][j - 1] + 1`**。

如果这两个字符不同，`dp[i][j]` 取 `dp[i - 1][j]` 和 `dp[i][j - 1]` 中的**较大值**。

`dp` 数组有 `m + 1` 行、`n + 1` 列，第 0 行和第 0 列对应**其中一个前缀为空串**的情况。

最后 `dp[m][n]` 即为所求的最长公共子序列的长度。

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length();
    int n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i - 1) == text2.charAt(j - 1))
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
        }
    }
    return dp[m][n];
}
```

#### 例 2：最长重复子数组

来源:[718 最长重复子数组](https://leetcode.cn/problems/maximum-length-of-repeated-subarray/)

> 给定两个整数数组 `nums1` 和 `nums2`，返回它们的最长公共子数组长度。

这一题的**子数组必须连续**，所以状态要记录以指定位置结尾的匹配长度。

`dp[i][j]` 表示**分别以 `nums1[i]` 和 `nums2[j]` 结尾**的最长公共子数组长度。

如果 `nums1[i] == nums2[j]`，且 `i` 和 `j` 都大于 0，则 `dp[i][j] = dp[i - 1][j - 1] + 1`。两元素相同且有一个下标为 0 时，`dp[i][j] = 1`。两元素不同时，**`dp[i][j] = 0`**。遍历时记录**所有状态中的最大值**。

```java
public int findLength(int[] nums1, int[] nums2) {
    int ans = 0;
    int m = nums1.length;
    int n = nums2.length;
    int[][] dp = new int[m][n];
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            int n1 = nums1[i];
            int n2 = nums2[j];
            if (n1 == n2) {
                dp[i][j] = (i > 0 && j > 0) ? dp[i - 1][j - 1] + 1 : 1;
                if (dp[i][j] > ans)
                    ans = dp[i][j];
            } else {
                dp[i][j] = 0;
            }
        }
    }
    return ans;
}
```

#### 例 3：编辑距离

来源:[72 编辑距离](https://leetcode.cn/problems/edit-distance/)

> 给定两个字符串 `word1` 和 `word2`，求将 `word1` 转换成 `word2` 所需的最少操作数。每次可以插入、删除或替换一个字符。

这题与 [583 两个字符串的删除操作](https://leetcode.cn/problems/delete-operation-for-two-strings/) 类似，可以从两个字符串的末尾入手，用较短前缀的编辑距离推导当前状态。

`dp[i][j]` 表示将 `word1` 的前 `i` 个字符转换成 `word2` 的前 `j` 个字符所需的**最少操作数**。

计算 `dp[i][j]` 时，比较三种转移。

- 从 `dp[i - 1][j]` 转移，多一次**删除** `word1[i - 1]` 的操作。
- 从 `dp[i][j - 1]` 转移，多一次**插入** `word2[j - 1]` 的操作。
- 从 `dp[i - 1][j - 1]` 转移。若两个末尾字符相同，无需额外操作。若不同，需要一次**替换**操作。

取**三种情况中的最小值**作为 `dp[i][j]`，最终答案为 `dp[m][n]`。

```java
public int minDistance(String word1, String word2) {
    int m = word1.length();
    int n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 0; i <= m; i++)
        dp[i][0] = i;
    for (int i = 0; i <= n; i++)
        dp[0][i] = i;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            int left = dp[i][j - 1] + 1;
            int down = dp[i - 1][j] + 1;
            int left_down = dp[i - 1][j - 1];
            if (word1.charAt(i - 1) != word2.charAt(j - 1))
                left_down++;
            dp[i][j] = Math.min(left, Math.min(down, left_down));
        }
    }
    return dp[m][n];
}
```

#### 例 4：最长回文子序列

来源:[516 最长回文子序列](https://leetcode.cn/problems/longest-palindromic-subsequence/)

> 给你一个字符串 `s`，返回 `s` 中最长回文子序列的长度。

这里只有一个字符串，可以用**区间的左右端点**来定义状态。`dp[i][j]` 表示 `s` 中从下标 `i` 到 `j`（含两端）的最长回文子序列长度。区间只有一个字符时，**`dp[i][i] = 1`**。

当 `i < j` 且 `s[i] == s[j]` 时，可以将这两个字符接在内部区间的最长回文子序列两端，得到 `dp[i][j] = dp[i + 1][j - 1] + 2`。**内部区间为空**时，长度为 2。

如果两端字符不同，`dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1])`。

```java
public int longestPalindromeSubseq(String s) {
    int n = s.length();
    int[][] dp = new int[n][n];

    for (int i = n - 1; i >= 0; i--) {
        dp[i][i] = 1;
        for (int j = i + 1; j < n; j++) {
            if (s.charAt(i) == s.charAt(j)) {
                dp[i][j] = (j - 1 >= i + 1) ? dp[i + 1][j - 1] + 2 : 2;
            } else {
                dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[0][n - 1];
}
```

也可以将 `s` 反转，再求原字符串与反转后字符串的**最长公共子序列长度**。

### 接雨水

来源:[42 接雨水](https://leetcode.cn/problems/trapping-rain-water/)

> 给定数组 `height`，其中每个元素表示一根宽度为 1 的柱子的高度。求这些柱子能接住的雨水总量。

每个位置的水位由左右两侧最高柱子中**较矮的一根**决定。水位高于当前柱子时，两者的高度差就是该位置能接的水量。

先**从左向右遍历**，用 `dp[i]` 记录只考虑左侧最高柱子时，第 `i` 个位置能接的水量上限。再**从右向左遍历**，计算只考虑右侧最高柱子时的水量上限。每次遍历都用一个变量记录目前遇到的最高柱子。

对每个位置取两侧水量上限中的较小值，再求和即可。

```java
public int trap(int[] height) {
    int sum = 0;
    int left = 0;
    int len = height.length;
    int[] dp = new int[len];
    for (int i = 0; i < height.length; i++) {
        if (height[i] > left)
            left = height[i];
        else
            dp[i] = left - height[i];
    }
    int right = 0;
    for (int i = len - 1; i >= 0; i--) {
        if (height[i] > right)
            right = height[i];
        else
            sum += Math.min(dp[i], right - height[i]);
    }
    return sum;
}
```

#### 扩展：柱状图中最大的矩形

来源:[84 柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/)

> 给定数组 `heights`，其中每个元素表示一根宽度为 1 的柱子的高度。求柱状图中能构成的最大矩形面积。

依次以每根柱子的高度为矩形高度，向左右寻找第一根比它矮的柱子，确定矩形的宽度并计算面积。取所有面积中的最大值，时间复杂度为 $O(n^2)$。

查找左右两侧第一根更矮的柱子，本质上是找**下一个更小元素**，可以用单调栈优化。

以查找左侧第一根更矮的柱子为例，设柱子 `x` 在 `y` 左侧，且 `x` 至少和 `y` 一样高。对于 `y` 右侧的柱子，只要 `x` 比它矮，`y` 就也比它矮，而且离它更近。处理 `y` 时就可以丢弃 `x`，使栈中的柱子下标按对应的高度**严格递增**。

遍历到每根柱子时，不断弹出**高度大于等于当前柱子**的栈顶元素。如果栈非空，此时的栈顶就是左侧第一根更矮的柱子。

和接雨水一样，分别从左向右、从右向左遍历，得到矩形能向两侧延伸的宽度。合并两侧面积时，**减去重复计算的当前柱子面积**。此时 `dp[i]` 表示包含第 `i` 根柱子、且与该柱子等高的最大矩形面积，取所有 `dp[i]` 中的最大值即可。

每轮遍历中，每根柱子最多入栈、出栈各一次，时间复杂度为 $O(n)$。

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();  // 按高度递增
    int ans = 0;
    int len = heights.length;
    int[] dp = new int[len];
    for (int i = 0; i < len; i++) {
        int high = heights[i];
        while (!stack.isEmpty() && high <= heights[stack.peek()]) {
            stack.pop();
        }
        // 更新 dp[i]
        int width = stack.isEmpty() ? (i + 1) : (i - stack.peek());
        dp[i] = width * high;
        stack.push(i);
    }

    stack = new ArrayDeque<>();
    for (int i = len - 1; i >= 0; i--) {
        int high = heights[i];
        while (!stack.isEmpty() && high <= heights[stack.peek()]) {
            stack.pop();
        }
        // 更新 dp[i]
        int width = stack.isEmpty() ? (len - i) : (stack.peek() - i);
        dp[i] += high * width - high;
        if (dp[i] > ans)
            ans = dp[i];
        stack.push(i);
    }
    return ans;
}
```
