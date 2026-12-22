# SPFA

> 从某一年开始，OI成功造出了一些silema数据，将SPFA时间复杂度卡到了n方。至此，关于SPFA，它死了。
>
> 但是我们还是好好再看它一眼：其实SPFA本质就是队列优化版的bellmanford。old bellmanford妄想每次遍历松弛所有的边，显然复杂度高到飞起。所以SPFA改成了每次只松弛距离刚刚变过的节点的出边
>
> 这里还有一个称不上优化的优化，我们可以让更短的边在队列中的位置更靠前，让收敛更快。但这样做并不能改变SPFA最坏复杂度，有时候时间复杂度甚至会上升，充其量只是个长得像dijkstra的SPFA虫豸版。

代码：
```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <queue>
#include <deque>
#define int long long
using namespace std;

const int INF = (1LL << 62) ,N = 2e5+10;

struct Edge
{
	int to;
	int w;
};

bool spfa(int n, vector <vector <Edge>>& g, int s, vector <int>& dist)
{
	dist.assign(n + 1, INF);
	vector <int> inq(n + 1, 0);
	vector <int> len(n + 1, 0);
	deque <int> q;
	
	dist[s] = 0;
	q.push_back(s);
	inq[s] = 1;
	while (!q.empty())
	{
		int u = q.front();
		q.pop_front();
		inq[u] = 0;
		for (auto e : g[u])
		{
			int v = e.to;
			int w = e.w;
			if (dist[u] + w < dist[v])
			{
				dist[v] = dist[u] + w;
				len[v] = len[u] + 1;
				if (len[v] >= n)
					return 0;
				if (!inq[v])
				{
					inq[v] = 1;
					if (!q.empty() && dist[q.front()] > dist[v])
						q.push_front(v);
					else
						q.push_back(v);
				}
			}
		}
	}
	return 1;
}

signed main()
{
	int n, m, s;
	cin >> n >> m >> s;
	vector <vector<Edge>> g(n + 1);
	for (int i = 0; i < m; i++)
	{
		int u, v, w;
		cin >> u >> v >> w;
		g[u].push_back({ v ,w });
	}
	vector <int> dist;
	spfa(n, g, s, dist);
	for (int i = 1; i <= n; i++)
		cout << dist[i] << " ";
	cout << endl;
	return 0;
}
```
