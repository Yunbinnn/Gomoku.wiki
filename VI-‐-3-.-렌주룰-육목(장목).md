## 육목(장목) 검사
오목인지 검사하는 것처럼 육목 이상인지 검사한다.
~~~
bool cRenjuRule::IsSix(int x, int y, int nStone)
{
	for (int i = 0; i < 8; i += 2)
	{
		if (GetStoneCount(x, y, nStone, i) >= 6) return true;
	}

	return false;
}
~~~