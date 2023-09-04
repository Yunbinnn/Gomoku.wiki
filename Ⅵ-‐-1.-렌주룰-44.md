## 쌍사 규칙
### 1.&nbsp;  4목 검사
착수하였을 때 해당하는 돌 기준 8방향으로 돌을 한번씩<br/>
두어보고, 4목이 되는지 안되는지 참과 거짓을 반환하는 함수 입니다.
~~~
bool cRenjuRule::IsFour(int x, int y, int nStone, int nDir)
{
	// 원래의 좌표 x, y를 대신하기 위한 변수
	int tx, ty;

	// 한 방향에 대하여 양끝을 검사하는데,
	// 한 쌍의 좌표 중 첫번째부터 검사하기 위함이다.
	nDir % 2 ? nDir -= 1 : nDir;

	// 해당 좌표에 착수한다.
	SetStone(x, y, nStone);

	// 다음으로 양끝을 검사
	for (int i = 0; i < 2; i++)
	{
		// 원래의 좌표를 중심으로 주어진 방향(nDir)에 대하여
		// 양쪽으로 이동하면서 빈곳을 찾아 그곳의 좌표를 얻어와야 되기에
		// 원래의 좌표가 변경이 된다. 따라서 양쪽을 검사하기 위해서
		// 대신할 변수가 필요하고, 매번 아래와 같이
		// 원래의 좌표를 받아서 검사가 진행되어야 한다.
		tx = x;
		ty = y;

		// 빈 곳이 있다면 그 좌표를 받아온다.
		if (IsEmpty(tx, ty, nStone, nDir + i))
		{
			if (IsFive(tx, ty, nStone, nDir + i))
			{
				// 오목이 되었다면 4이기 때문에
				// 돌을 들어내고 참을 리턴한다.
				SetStone(x, y, LINE);
				return true;
			}
		}
	}

	// 검사를 해봤지만 4가 아니라고 해도 돌을 들어낸다.
	SetStone(x, y, LINE);
	return false;
}
~~~

### 2. 열린 4인지 검사
돌이 연속으로 4개이고 끝에 돌을 놓았을 때 오목이 되면 열린 4라고 판단합니다.
~~~
int cRenjuRule::IsOpenFour(int x, int y, int nStone, int nDir)
{
	// 열린 4가 될 때는 양쪽에 돌을 놓았을 때
	// 양쪽 모두 오목이 되어야 하기 때문에
	// 두 좌표 전부 4가 되는지 검사를 위한 변수이다.
	int tx, ty;

	int sum = 0;

	nDir % 2 ? nDir -= 1 : nDir;
	SetStone(x, y, nStone);

	for (int i = 0; i < 2; i++)
	{
		tx = x;
		ty = y;
		// 여기까지는 Four()함수와 같다.
		if (IsEmpty(tx, ty, nStone, nDir + i))
		{
			if (IsFive(tx, ty, nStone, nDir + i)) sum++;
		}
	}

	SetStone(x, y, LINE);

	// 양쪽으로 모두가 오목이 되었을때만 열린 4 이다.
	if (sum == 2)
	{
		// 열린 4일 때는 특이하게 한 줄에 44가 될 수 있다.
		// 1234567    12345678
		// 0 0 0 0    00  0 00
		// 위와 같은 상황에서 4좌표에 돌이 놓이게 되면
		// 양쪽이 모두 4가 되어 한줄에서 44가 발생한다.
		// 때문에 0000 이와 같이 연속일 때는 4가 하나이기 때문에
		// 검사를 하여 갯수를 정확하게 만들어준다.
		if (GetStoneCount(x, y, nStone, nDir) == 4) sum = 1;
	}
	// sum이 2가 아니라면 열린 4가 아니므로 0으로 초기화
	else sum = 0;

	return sum;
}
~~~
### 3. 쌍사 검사
IsFour 함수와 IsOpenFour 함수를 모두 사용하여<br/>
착수하려는 위치가 쌍사 금수규칙이 적용되는 자리인지<br/>
판단하는 함수입니다.
~~~
bool cRenjuRule::IsDoubleFour(int x, int y, int nStone)
{
	int cnt = 0;

	// 좌표를 중심으로 각각의 줄에 대하여 4를 검사한다.
	for (int i = 0; i < 8; i += 2)
	{
		// OpenFour()에서는 한 줄에 44가 나올 수 있으니 검사하고
		if (IsOpenFour(x, y, nStone, i) == 2) return true;

		// 열린 4도 4이니 4를 검사하여 2개 이상이면 쌍사 이다.
		else if (IsFour(x, y, nStone, i)) cnt++;

		if (cnt >= 2) return true;
	}

	return false;
}
~~~