## 오목판 그리기
### 1. 포인터 배열에 기호들 저장 및 함수를 통한 색깔 지정
아래에 있는 함수 getLineNumber의 반환 값을 얻어와서<br/>
const char* 배열의 N번째 기호를 해당하는 좌표에 출력합니다.
~~~
// getLineNumber 함수에서 반환된 숫자 값에 의해
// const char* 배열 안의 기호중 해당 배열 번호에 해당하는 기호가
// 오목판으로써 그려진다.
void cDraw::printData(int& x, int& y, int type)
{
	if (x < 1) x = 1;
	else if (y < 1) y = 1;
	else if (x > SIZE) x = SIZE;
	else if (y > SIZE) y = SIZE;

	const int color[] = { BLACK, WHITE, BLACK, BLACK, BLACK, BLACK, BLACK };
	const char* shape[] = { "┌", "┬", "┐", "├", "┼", "┤", "└", "┴", "┘", "●", "●", "□" };

	SetColor(color[type], DARK_YELLOW);

	// 각 좌표마다 들어갈 선의 종류가 다르기 때문에
	// 어떤걸 그려야 할지 좌표를 주고 모양을 가져온다.
	if (type == LINE) type = getLineNumber(x, y);
	// 선은 0-8까지 이고, 그 뒤에 돌이 배치되어 있으니 9를 더해준다.
	else type += 9;
	gotoxy((x + nX - 1) * 2, y + nY - 1);
	printf("%s", shape[type]);
	SetColor(GRAY);
}
~~~

### 2. printData의 매개변수 x, y 값을 똑같이 받아옴
printData 함수의 x, y 값을 받아와서 x, y 좌표를 조건문에 대입하여<br/> 
특정 좌표마다 printData의 const char* 배열의 N번째 기호를 출력하기 위한<br/>
숫자를 반환하여 오목판이 완성되게 됩니다.
~~~
// (x, y) 값에 따라 특정 숫자를 반환한다. 
int cDraw::getLineNumber(int x, int y)
{
	// 왼쪽 세로줄
	if (x == 1)
	{
		// x, y가 전부 0이라면 왼쪽 상단 모서리
		if (y == 1) return 0;
		// 왼쪽 하단 모서리
		else if (y == SIZE) return 6;
		// 왼쪽 세로줄
		else return 3;
	}
	// 오른쪽 세로줄
	else if (x == SIZE)
	{
		// 오른쪽 상단 모서리
		if (y == 1) return 2;
		// 오른쪽 하단 모서리
		else if (y == SIZE) return 8;
		// 오른쪽 세로줄
		else return 5;
	}
	// 윗쪽 가로줄
	else if (y == 1) return 1;
	// 아래쪽 가로줄
	else if (y == SIZE) return 7;
	// 마지막 가운데 십자 모양
	else return 4;
}

// 가로와 세로줄의 좌표를 숫자와 알파벳으로 표시한다.
void cDraw::printNum() {}
~~~
### 3. 싱글톤 패턴으로 인스턴스 된 pDraw 사용
~~~
// 오목판을 그린다.
void cGomoku::drawBoard()
{
	pDraw()->printNum();

	for (int i = 1; i <= SIZE; i++)
	{
		for (int j = 1; j <= SIZE; j++)
		{
			pDraw()->printData(j, i, LINE);
		}
	}
}
~~~