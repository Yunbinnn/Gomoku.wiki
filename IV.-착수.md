## 오목알 착수

### 1) 방향 지정 함수
<p>8개의 숫자는 각 8개의 방향을 나타냅니다.<br/>
배열의 순서대로 서, 동, 북, 남, 북서, 남동, 남서, 북동<br/>
2배열씩 한쌍이 되어 가로 세로 대각선의 양쪽을 표시합니다.</p>

~~~
void cRenjuRule::GetDirTable(int& x, int& y, int nDir)
{
	int dx[] = { -1,  1,  0,  0, -1,   1,  -1,   1 };
	int dy[] = { 0,  0, -1,  1, -1,   1,   1,  -1 };

	x = dx[nDir];
	y = dy[nDir];
}
~~~
### 2) 방향지정 후 해당 방향으로 빈곳을 체크
주어진 방향으로 좌표를 옮겨 빈 곳을 찾아<br/>
그곳의 좌표를 알려주는 역할
~~~
bool cRenjuRule::IsEmpty(int& x, int& y, int nStone, int nDir)
{
	int dx, dy;

	// 방향 Table에서 dx, dy 값을 가져온다.
	// 만약 nDir이 0이라면 dx = -1, dy = 0이다.
	GetDirTable(dx, dy, nDir);

        // 빈 곳이 나올 때 까지 돌을 dx,dy 방향만큼 계속 이동하여 검사한다.
	for (; nBoard[y][x] == nStone; x += dx, y += dy);

	// nStone이 아니라 해서 전부 LINE이라 할 수 없다.
	// 다른 돌이거나 바둑판을 벗어난 곳 일수도 있으니
	// 그곳이 LINE일 때만 참을 반환한다.
	if (nBoard[y][x] == LINE) return true;
	else return false;
}
~~~
### 3) 빈곳이 아님을 확인하는 또 다른 함수

이 함수는 메시지 출력 용도 함수 입니다.
~~~
// 오목알 놓을 자리를 체크한다.
bool cGomoku::isOccupy()
{
	return arrBoard[y][x] != LINE;
}
~~~
### 4) 착수 하는 함수
isOccupy 함수를 호출하여 이미 있다면 OCCUPIED를 반환하여 해당 하는<br/>
메시지를 출력합니다. 만약 그게 아니라면 돌을 착수하여 저장 후,<br/>
오목인지 검사하여 결과 값을 반환합니다.
~~~
int cGomoku::placement(int ax, int ay, int nStone)
{
	setXY(ax, ay);
	if (isOccupy()) return OCCUPIED;

	int returnValue = CHANGE;
	renjurule.SetBoard(arrBoard);
	if (renjurule.IsFive(x, y, nStone) || renjurule.IsSix(x, y, nStone)) returnValue = FIVEMOK;
	saveBoard(nStone);

	return returnValue;
}
~~~
