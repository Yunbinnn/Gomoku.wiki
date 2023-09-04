## 기본적인 오목의 룰

돌이 다섯개가 연속으로 놓여졌으면 그 돌이 승리

### 1. 연속 되는 돌을 세는 함수
GetDirTable 함수에서 각 8방향을 가져와 각 방향마다<br/>
연속되는 돌들의 개수를 세어냅니다. 돌을 하나씩 셀 때마다<br/>
카운트(cnt)값이 1씩 증가하여 연속된 돌의 개수를 반환하게 됩니다.
~~~
int cRenjuRule::GetStoneCount(int x, int y, int nStone, int nDir)
{
	int dx, dy;
	int tx = x;
	int ty = y;
	int cnt = 0;

	// 착수할 곳이 LINE이 아니라면 착수할 수 없다.
	// 0(거짓)을 반환
	if (nBoard[y][x] != LINE) return 0;

	SetStone(x, y, nStone);

	// 방향 Table에서 dx, dy 값을 가져와
	GetDirTable(dx, dy, nDir);
	// 착수한 곳에서 부터 nDir방향으로 같은 돌의 갯수를 센다.
	for (; nBoard[y][x] == nStone; x += dx, y += dy) cnt++;

	// 방향 Table이 하나로 되어있고,
	// 순서는 항상 (동, 서) 또는 (남, 북)으로 되어 있어
	// nDir이 홀수일 때는 -1만큼 뺀 방향을 검사하여야 한다.
	// 그렇지 않고 다음 방향이라고 무심코 +1을 해버리면
	// 만약 nDir이 동쪽(1)이라면 서쪽(0)을 검사해야 되는데
	// +1해서 2가되면 서쪽(0)이 아닌 북쪽(2)을 검사하게 된다.
	// 이를 방지하기 위해 3항 연산자를 이용해
	// 조건에 맞는 방향을 인수로 넘기게 하였다. 
	GetDirTable(dx, dy, nDir % 2 ? nDir - 1 : nDir + 1);

	// x, y의 값이 위의 연산들에 의해 첫 좌표를 벗어낫기 때문에
	// 첫 좌표 값에 다음 방향으로 한칸 옮겨서 그곳에서부터
	// 돌의 갯수를 세기 시작한다.
	// 위에서 돌을 놓았던 곳을 세었기 때문에 중복체크를 방지하기 위해서이다.
	x = tx + dx;
	y = ty + dy;
	for (; nBoard[y][x] == nStone; x += dx, y += dy)cnt++;

	// 돌의 갯수를 다 세었다면 돌을 들어낸다.
	SetStone(tx, ty, LINE);
	return cnt;
}
~~~
### 2. 오목인지 검사하는 함수
위의 GetStoneCount 함수가 반환하는 cnt 값을 받아와서<br/>
그 수가 5 라면 오목이라고 참을 반환 해주는 함수들이며,<br/><br/>
두 함수 중 첫번째는 8방향으로 검사할때 사용하는 함수이고,<br/>
두번째 함수는 특정 방향에 대해서만 오목인지를 검사하는 함수입니다.
~~~
// 돌을 8방향으로 세어 오목인지 검사하는 함수
bool cRenjuRule::IsFive(int x, int y, int nStone)
{
	// 방향 Table의 값이 8이니까 8까지 검사하고
	// 증가분이 +=2 인건
	// 아래 GetStoneCount()함수 안에서 양끝을 검사하기 때문이다.
	for (int i = 0; i < 8; i += 2)
	{
		if (GetStoneCount(x, y, nStone, i) == 5) return true;
	}

	return false;
}

// 특정 방향에 대해서만 돌을 세어 오목인지 검사하는 함수
bool cRenjuRule::IsFive(int x, int y, int nStone, int nDir)
{
	if (GetStoneCount(x, y, nStone, nDir) == 5) return true;

	return false;
}
~~~
