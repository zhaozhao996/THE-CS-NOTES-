---
tags:
  - STL
  - 速查
  - C++
  - reference
level: 附录
---

# 01 常用 STL 速查表

> 比赛时快速查阅 STL 用法的手册

---

## vector

```cpp
#include <vector>
vector<int> v;              // 空 vector
vector<int> v(n);           // n 个 0
vector<int> v(n, val);      // n 个 val
vector<int> v = {1,2,3};    // 初始化列表

v.push_back(x);             // 末尾添加
v.pop_back();               // 末尾删除
v.size();                   // 大小
v.empty();                  // 是否为空
v.clear();                  // 清空
v.front(); v.back();        // 首/尾元素
v[i];                       // 下标访问
v.insert(v.begin()+i, x);   // 在位置 i 插入 x
v.erase(v.begin()+i);       // 删除位置 i 的元素

// 二维
vector<vector<int>> mat(n, vector<int>(m, 0));
```

---

## string

```cpp
#include <string>
string s;                   // 空字符串
string s = "hello";
string s(5, 'a');           // "aaaaa"

s.length(); s.size();       // 长度
s[i];                       // 下标访问
s += " world";              // 拼接
s + t;                      // 拼接（不修改原字符串）
s.substr(pos, len);         // 子串
s.find("ll");               // 查找，返回位置或 string::npos
s.find('o');
s.insert(pos, "xx");        // 插入
s.erase(pos, len);          // 删除
s.replace(pos, len, "xx");  // 替换

to_string(42);              // 数字 → 字符串
stoi("42");                 // 字符串 → int
stoll("123");               // 字符串 → long long
stod("3.14");               // 字符串 → double
```

---

## stack

```cpp
#include <stack>
stack<int> st;
st.push(x);                 // 压入
st.pop();                   // 弹出（不返回值！）
st.top();                   // 栈顶
st.empty(); st.size();
```

---

## queue / deque

```cpp
#include <queue>
queue<int> q;
q.push(x);    q.pop();
q.front();    q.back();
q.empty();    q.size();

#include <deque>
deque<int> dq;
dq.push_back(x);   dq.push_front(x);
dq.pop_back();     dq.pop_front();
dq.front();        dq.back();
dq[i];  // 随机访问
```

---

## priority_queue

```cpp
#include <queue>
// 大顶堆（默认）
priority_queue<int> pq;

// 小顶堆
priority_queue<int, vector<int>, greater<int>> min_pq;

// 自定义比较
struct Node { int val, idx; };
bool operator<(const Node& a, const Node& b) {
    return a.val < b.val;  // 大顶堆
}
priority_queue<Node> pq;

pq.push(x);  pq.pop();  pq.top();
pq.empty();  pq.size();
```

---

## set / multiset / unordered_set

```cpp
#include <set>
#include <unordered_set>

set<int> s;                     // 有序不重复
s.insert(x);  s.erase(x);
s.count(x);   s.find(x);  // 迭代器或 s.end()
// 遍历：for (int x : s)

multiset<int> ms;               // 有序可重复
// 操作同 set

unordered_set<int> us;          // 无序不重复，O(1)
// 操作同 set，但遍历无序
```

---

## map / unordered_map

```cpp
#include <map>
#include <unordered_map>

map<string, int> mp;            // 有序
mp["key"] = value;
mp.count("key");  // 是否存在
mp.erase("key");
// 遍历：for (auto& [k, v] : mp)

unordered_map<string, int> ump; // 无序，O(1) 平均
// 操作同 map
```

---

## algorithm

```cpp
#include <algorithm>

// 排序
sort(arr, arr + n);                         // 数组
sort(v.begin(), v.end());                   // vector
sort(v.begin(), v.end(), greater<int>());   // 降序
sort(v.begin(), v.end(), [](int a, int b)
     { return a > b; });                    // 自定义

// 二分（要求有序）
binary_search(v.begin(), v.end(), x);       // 是否存在
lower_bound(v.begin(), v.end(), x);         // 第一个 ≥ x
upper_bound(v.begin(), v.end(), x);         // 第一个 > x

// 其他
reverse(v.begin(), v.end());                // 反转
max(a, b); min(a, b);                       // 最值
max_element(v.begin(), v.end());            // 返回迭代器
min_element(v.begin(), v.end());
swap(a, b);
next_permutation(v.begin(), v.end());       // 下一个排列
unique(v.begin(), v.end());                 // 去重（需先排序）
count(v.begin(), v.end(), val);             // 计数
find(v.begin(), v.end(), val);              // 查找
fill(v.begin(), v.end(), val);              // 填充
```

---

## 其他常用

```cpp
#include <numeric>
accumulate(v.begin(), v.end(), 0LL);   // 求和
gcd(a, b); lcm(a, b);                  // C++17

#include <cstring>
memset(arr, 0, sizeof(arr));           // 初始化为0
memset(arr, -1, sizeof(arr));          // 初始化为-1
memset(arr, 0x3f, sizeof(arr));        // 初始化为"无穷大"

#include <cctype>
isalpha(c); isdigit(c); isspace(c);
islower(c); isupper(c);
tolower(c); toupper(c);

#include <cmath>
abs(x); fabs(x); sqrt(x);
pow(a, b); ceil(x); floor(x); round(x);
log(x); log10(x);
```

---

---

## 考前速查清单（蓝桥杯版）

> 比赛前 5 分钟快速浏览，确保不遗漏关键 STL 用法

### 高频 STL 速记

```
vector    → push_back / pop_back / []  / size
string    → find / substr / to_string / stoi
stack     → push / pop / top
queue     → push / pop / front / back
deque     → push_front/back / pop_front/back
priority_queue → push / pop / top（默认大顶堆，greater 小顶堆）
set       → insert / count / erase（log n 有序）
map       → [] / count / erase（按键访问）
sort      → sort(v.begin(), v.end()) / sort(v.rbegin(), v.rend())
lower_bound → 第一个 ≥ x 的位置（必须有序）
upper_bound → 第一个 > x 的位置（必须有序）
binary_search → 是否有 x（必须有序）
reverse   → 反转
next_permutation → 全排列
```

### 易混点对比

| 场景 | 正确写法 | 错误写法 |
|------|---------|---------|
| int 最大 | `INT_MAX` | `MAX_INT` |
| long long 格式符 | `scanf(\"%lld\")` | `scanf(\"%d\")` |
| unsigned 循环 | `for (int i = n-1; i >= 0; i--)` | `for (unsigned i = n-1; i >= 0; i--)` |
| 浮点数比较 | `fabs(a-b) < EPS` | `a == b` |
| memset 初始化 | `memset(arr, 0, sizeof(arr))` | `memset(arr, 1, sizeof(arr))` |
| vector 赋值 | `vector<int> v(n, val)` | `v[0] = val`（未分配时） |
| string 转 int | `stoi(s)` | `atoi(s.c_str())`（可用但 C 风格） |
| 二维 vector | `vector<vector<int>> v(n, vector<int>(m))` | `vector<vector<int>> v(n, m)` |

### C++17 新增实用特性

```cpp
// 结构化绑定
for (auto [k, v] : mp) { /* ... */ }
auto [minIt, maxIt] = minmax_element(v.begin(), v.end());

// if 内部变量声明
if (auto it = s.find(x); it != s.end()) { /* 使用 it */ }

// gcd / lcm（<numeric>）
int g = gcd(a, b);
int l = lcm(a, b);

// clamp
int x = clamp(val, lo, hi);  // 限制在 [lo, hi] 范围内
```

## 教材对照

> 📖 **教材对照**：参考《深入浅出程序设计竞赛（基础篇）》\"STL 快速入门\"章节

教材在该章节中详细介绍了 STL 的核心容器和算法，建议重点掌握：
1. **vector**：最常用的动态数组，理解其内存分配机制
2. **algorithm 中的 sort、lower_bound、next_permutation**：比赛中的高频调用
3. **stack 和 queue**：理解 LIFO 和 FIFO 的应用场景
4. **priority_queue**：默认大顶堆，注意自定义比较
5. **string**：掌握 find、substr、to_string 的 OJ 中高频用法

---

**下一节**：[[02-算法复杂度速查表]]
