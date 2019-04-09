#include<bits/stdc++.h>
#define ll long long int
#define MOD 1000000007
#define PI 3.1415926535
#define pb(a) push_back(a)
#define Sort(a) sort(a.begin(),a.end())
#define fileio freopen("input.txt","r",stdin); freopen("output.txt","w",stdout);
using namespace std;
ll cost[100001];
vector<ll> arr[300001];
vector<ll> arev[300001];

int visited[100001];
stack<ll> stak;
const int INF = 0x3f3f3f3f;
void dfs(int i)
{
	visited[i]=1;
	for(int x=0;x<arr[i].size();x++)
	{
		if(!visited[arr[i][x]])
		{
		dfs(arr[i][x]);	
		}
	}
	stak.push(i);
}
vector<ll> s;
void dfs2(int i)
{
	visited[i]=1;
	s.pb(i);
	for(int x=0;x<arev[i].size();x++)
	{
		if(visited[arev[i][x]]==0)
			dfs2(arev[i][x]);
	}
}

int main()
{
int n;
cin>>n;
for(int i=1;i<=n;i++)cin>>cost[i];
ll m;cin>>m;
for(int i=0;i<m;i++)
{
	ll u,v;
	cin>>u>>v;
	arr[u].pb(v);
	arev[v].pb(u);
}
for(int i=1;i<=n;i++)
{
	if(!visited[i])
	dfs(i);
}
for(int i=0;i<100001;i++)
visited[i]=0;

vector< vector<ll> > scc;
while(!stak.empty()){
	ll v=stak.top();
	stak.pop();
	if(visited[v]==0)
	{
		//vector<ll> s;
		dfs2(v);
		scc.pb(s);
		s.clear();	
	}
}
//cout<<"----------------------\n";
ll ans=0;
ll count=0;
ll cans=1;
for(int i=0;i<scc.size();i++)
{
	if(scc[i].size()==1)
	{
		ans=(ans+cost[scc[i][0]]);
	//	countgz=1;
	}
	else
	{
		
		//countgz++;
		ll mincost=INT_MAX;
		for(int j=0;j<scc[i].size();j++)
		{
			mincost=min(mincost,cost[scc[i][j]]);
		}
		ans+=mincost;
		for(int j=0;j<scc[i].size();j++)
		{
			if(mincost==cost[scc[i][j]])
			{
				count++;
			}
		}
		cans=((cans%MOD)*count%MOD)%MOD;
		count=0;
	}
}
cout<<ans<<" "<<cans%MOD;


return(0);
}
