---
tags:
  - C++
  - STL
  - vector
  - map
  - set
  - algorithm
level: 零基础
---

# 12 STL 快速入门

> 🎯 **目标**：快速掌握竞赛中最常用的 STL 容器和算法，它们是你的"武器库"

---

## 1. 什么是 STL？

**STL**（Standard Template Library，标准模板库）是 C++ 内置的一套数据结构和算法库。

> 💡 蓝桥杯中有 STL 和没 STL，就像有武器和空手打架。**STL 必须熟练！**

---

## 2. vector（动态数组）⭐

最常用的容器，没有之一。

```cpp
#include <vector>

vector<int> v;                    // 空数组
vector<int> v2(10);               // 10个元素，全0
vector<int> v3(10, -1);           // 10个元素，全-1
vector<int> v4 = {1, 2, 3};       // 初始化列表

v.push_back(x);     // 末尾添加
v.pop_back();       // 末尾删除
v.size();           // 元素个数
v.empty();          // 是否为空
v.clear();          // 清空
v.resize(n);        // 调整大小
v.front();          // 第一个元素
v.back();           // 最后一个元素
v[i];               // 下标访问
```

### 二维 vector
```cpp
int n = 5, m = 5;
vector<vector<int>> grid(n, vector<int>(m, 0));

// 不规则的"锯齿"数组
vector<int> adj[1005];  // 邻接表（图的存储，后面会学）
```

---

## 3. string（字符串）⭐

```cpp
#include <string>

string s = "hello";
s.length();          // 长度
s[i];                // 访问字符
s += " world";       // 拼接
s.substr(pos, len);  // 子串
s.find("ll");        // 查找，找不到返回 string::npos
s == s2;             // 比较
to_string(42);       // 数字转字符串
stoi("42");          // 字符串转数字
```

---

## 4. pair（二元组）⭐

```cpp
#include <utility>

pair<int, int> p = {3, 5};
p.first;             // 3
p.second;            // 5
auto p2 = make_pair(1, 2);

// pair 可以自动比较（先 first，再 second）
vector<pair<int, int>> vp;
sort(vp.begin(), vp.end());  // 默认升序
```

---

## 5. stack（栈）

```cpp
#include <stack>

stack<int> st;
st.push(x);      // 压入
st.pop();        // 弹出（不返回值！）
st.top();        // 栈顶元素
st.empty();      // 是否为空
st.size();       // 大小

// ⚠️ pop() 不返回值！先 top() 获取，再 pop()
int val = st.top();
st.pop();
```

---

## 6. queue（队列）

```cpp
#include <queue>

queue<int> q;
q.push(x);       // 入队
q.pop();         // 出队（不返回值）
q.front();       // 队首
q.back();        // 队尾
q.empty();
q.size();
```

---

## 7. deque（双端队列）

```cpp
#include <deque>

deque<int> dq;
dq.push_back(x);     // 尾部插入
dq.push_front(x);    // 头部插入
dq.pop_back();       // 尾部删除
dq.pop_front();      // 头部删除
dq.front();          // 头部元素
dq.back();           // 尾部元素
dq[i];               // 随机访问
```

---

## 8. priority_queue（优先队列/堆）⭐⭐⭐

```cpp
#include <queue>

// 大顶堆（默认）：最大的在队首
priority_queue<int> pq;
pq.push(x);      // 插入
pq.pop();        // 删除队首
pq.top();        // 队首（最大元素）

// 小顶堆：最小的在队首
priority_queue<int, vector<int>, greater<int>> min_pq;

// 自定义比较（结构体）
struct Node {
    int val, idx;
    bool operator<(const Node &o) const {
        return val < o.val;  // 大顶堆
    }
};
priority_queue<Node> pq;
```

---

## 9. set / multiset（集合）

```cpp
#include <set>

set<int> s;          // 有序集合，不重复
s.insert(x);         // 插入
s.erase(x);          // 删除
s.count(x);          // 是否存在（0 或 1）
s.find(x);           // 返回迭代器，找不到返回 s.end()
s.size();

// 遍历（自动升序）
for (int x : s) { cout << x << " "; }

multiset<int> ms;    // 允许重复元素的有序集合
// 操作和 set 类似，但 count 可能 > 1
```

---

## 10. map / unordered_map（映射/字典）⭐⭐⭐

```cpp
#include <map>
#include <unordered_map>

map<string, int> mp;                  // 有序映射（红黑树）
mp["key"] = value;                    // 插入或修改
mp.count("key");                      // 是否存在
mp.erase("key");                      // 删除
for (auto &[k, v] : mp) { ... }      // 遍历

unordered_map<string, int> ump;       // 无序映射（哈希表，更快！）
// 操作和 map 相同，但遍历顺序不确定

// 竞赛常用：频率统计
unordered_map<int, int> freq;
for (int x : arr) freq[x]++;
```

| 容器 | 插入 | 查找 | 删除 | 有序 |
|------|------|------|------|------|
| `map` | O(log n) | O(log n) | O(log n) | ✅ |
| `unordered_map` | O(1) 平均 | O(1) 平均 | O(1) 平均 | ❌ |

---

## 11. algorithm（算法库）⭐⭐⭐

```cpp
#include <algorithm>

// 排序
sort(arr, arr + n);                  // 数组排序
sort(v.begin(), v.end());            // vector 排序
sort(v.begin(), v.end(), greater<int>());  // 降序

// 自定义比较
bool cmp(int a, int b) { return a > b; }
sort(v.begin(), v.end(), cmp);

// 二分查找（要求有序）
binary_search(v.begin(), v.end(), x);           // 是否存在
lower_bound(v.begin(), v.end(), x);             // 第一个 >= x 的位置
upper_bound(v.begin(), v.end(), x);             // 第一个 > x 的位置
int idx = lower_bound(v.begin(), v.end(), x) - v.begin();  // 转下标

// 其他常用
reverse(v.begin(), v.end());                    // 反转
max(a, b); min(a, b);                           // 最值
swap(a, b);                                     // 交换
int mx = *max_element(v.begin(), v.end());       // 最大值
int mn = *min_element(v.begin(), v.end());       // 最小值
next_permutation(v.begin(), v.end());            // 下一个排列
unique(v.begin(), v.end());                      // 去重（需先排序）
count(v.begin(), v.end(), val);                  // 计数
find(v.begin(), v.end(), val);                   // 查找
```

---

## 12. 竞赛 STL 选择速查

| 需求 | 用什么 |
|------|--------|
| 动态数组 | `vector` |
| 字符串处理 | `string` |
| 键值对映射 | `unordered_map`（快）/ `map`（有序） |
| 去重/有序集合 | `set` |
| 最大/最小堆 | `priority_queue` |
| 后进先出 | `stack` |
| 先进先出 | `queue` |
| 双端操作 | `deque` |
| 排序/二分/排列 | `<algorithm>` |

---

## 📝 本节练习

1. 用 vector 存储 10 个数，用 sort 排序后输出
2. 用 map 统计一个字符串中每个字符的出现次数
3. 用 priority_queue 找出数组中的前 K 大元素
4. 用 set 对数组去重
5. 用 next_permutation 输出 1~4 的所有排列

---

## 📖 教材深化：STL——竞赛中的武器库

《深入浅出程序设计竞赛（基础篇）》在 STL 章节中，将 STL 比作**竞赛生的“瑞士军刀”**：

1. **STL 不是黑魔法**：书中强调，STL 的底层实现都是经典的数据结构——`vector` 是动态数组、`map` 是红黑树、`unordered_map` 是哈希表、`priority_queue` 是堆。理解底层原理有助于选择合适的容器和评估性能。
2. **`sort` 的复杂度保证**：作者专门用一个方框注明，C++ 标准要求 `sort` 的时间复杂度为 O(n log n)，实现是内省排序（IntroSort）——快速排序+堆排序+插入排序的混合体。这是竞赛中最常用的排序方式。
3. **`unordered_map` 的注意事项**：书中提醒，`unordered_map` 的平均复杂度虽然是 O(1)，但在哈希冲突严重时会退化为 O(n)。竞赛中如果对时间要求苛刻且元素有序，`map` 的 O(log n) 反而更稳定。
4. **迭代器失效**：书中用一整页列举了各种 STL 容器的**迭代器失效条件**——例如 `vector` 在 `push_back` 可能导致重新分配，使所有迭代器失效；`map` 的插入操作不会使现有迭代器失效。这是 STL 中最隐蔽的坑之一。

---

## 🏆 更多练习

| 难度 | 题目 | 说明 |
|------|------|------|
| ⭐ | **成绩统计** | 用 `map<string, int>` 存储学生姓名和分数，支持查询、修改、删除操作 |
| ⭐⭐ | **合并有序数组** | 输入两个有序数组，用 `merge` 算法合并为一个有序数组（`<algorithm>` 中的 `merge` 函数） |
| ⭐⭐ | **滑动窗口最大值** | 给定数组和 k，用 `deque` 实现滑动窗口，输出每个窗口的最大值。**经典面试/竞赛题** |
| ⭐⭐⭐ | **前 K 高频元素** | 给定一个数组，用 `unordered_map` 统计频率，用 `priority_queue`（小顶堆）找出出现频率前 K 高的元素 |
| ⭐⭐⭐ | **括号匹配增强版** | 用 `stack` 实现判断括号字符串是否合法。进阶：同时输出第一个不匹配的括号位置 |

---

## ⚠️ 竞赛中的坑

### 坑 1：`stack`/`queue` 的 `pop()` 不返回值
```cpp
int val = st.pop();   // ❌ 编译错误！pop() 返回 void
int val = st.top();   // ✅ 先取栈顶
st.pop();             // ✅ 再弹出
```

### 坑 2：`priority_queue` 默认是大顶堆
```cpp
priority_queue<int> pq;  // 默认大顶堆（最大值在 top）
pq.push(3); pq.push(1); pq.push(5);
cout << pq.top();        // 5，不是 1
// 要小顶堆：priority_queue<int, vector<int>, greater<int>> pq;
```

### 坑 3：迭代器失效
```cpp
vector<int> v = {1, 2, 3};
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it == 2) v.erase(it);  // ❌ erase 后 it 失效，继续 ++it 是未定义行为
}
// ✅ 正确写法：it = v.erase(it);
```

### 坑 4：`set` 和 `unordered_set` 的选择
- `set` 元素自动排序，但插入和查找都是 O(log n)
- `unordered_set` 不排序，但平均 O(1) 的查找
- 不排序时用 `unordered_set` 更快，需要有序时用 `set`

---

## ✅ 代码规范检查清单

- [ ] 容器类型选择是否合理？（需要有序？允许重复？）
- [ ] `stack`/`queue` 的 `pop()` 是否先取了值？
- [ ] 迭代器操作是否考虑了失效问题？
- [ ] `sort` 自定义比较函数是否满足严格弱序？
- [ ] `unordered_map` 的自定义类型是否提供了哈希函数？
- [ ] `priority_queue` 的模板参数是否正确？（小顶堆要写 `greater<T>`）
- [ ] `lower_bound`/`upper_bound` 是否在有序容器上使用？

> 📖 教材对照：参考《深入浅出程序设计竞赛（基础篇）》第 9 章，完成课后习题 P53-P60

---

## 📝 进度自测

1. **`vector` 在 `push_back` 时，迭代器什么情况下会失效？**
   - 答案：当 `push_back` 导致 `vector` 容量不足而重新分配内存时，所有指向元素的迭代器、指针和引用都会失效

2. **`priority_queue` 默认是大顶堆还是小顶堆？如何改为小顶堆？**
   - 答案：默认是大顶堆（最大值在 top）。小顶堆声明：`priority_queue<int, vector<int>, greater<int>> pq;`

3. **`map` 和 `unordered_map` 的区别是什么？什么场景该用哪个？**
   - 答案：`map` 基于红黑树，有序，O(log n) 操作；`unordered_map` 基于哈希表，无序，平均 O(1) 操作。需要有序遍历或稳定性需求用 `map`，追求速度用 `unordered_map`

---

> 🎉 **恭喜完成第一部分！** 你已经掌握了 C++ 的基础语法和 STL 常用工具。
> 接下来进入第二部分：[[02-基础算法/01-复杂度分析]]
