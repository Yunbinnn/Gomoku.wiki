## 쌍삼 규칙
### 1. 열린 3검사
~~~
bool cRenjuRule::IsOpenThree(int x, int y, int nStone, int nDir)
{
	int tx, ty;

	SetStone(x, y, nStone);

	for (int i = 0; i < 2; i++)
	{
		tx = x;
		ty = y;

		if (IsEmpty(tx, ty, nStone, nDir += i))
		{
			// 33은 돌을 하나 더 놓았을 때 반드시 열린 4이어야 하고,
			// 한 점 놓을 자리가 44, 6목 또 다른 33
			// 즉 금수 자리가 아니어야 한다.
			if ((IsOpenFour(tx, ty, nStone, nDir) == 1) && (!IsForbidden(tx, ty, nStone)))
			{
				// 위 조건을 만족하는 자리이면 3이므로 돌을 제거하고 참을 리턴한다.
				SetStone(x, y, LINE);
				return true;
			}
		}
	}

	SetStone(x, y, LINE);
	return false;
}
~~~
### 2. 쌍삼 검사
~~~
// 쌍삼 규칙 체크
bool cRenjuRule::IsDoubleThree(int x, int y, int nStone)
{
	int cnt = 0;

	for (int i = 0; i < 8; i += 2)
	{
		if (IsOpenThree(x, y, nStone, i)) cnt++;

		if (cnt >= 2) return true;
	}

	return false;
}
~~~