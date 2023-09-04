## 무르기 관련 함수들
한 수 물리기 위한함수
~~~
// 오목알이 착수 되면 보드에 오목알을 그리고
// 보드 배열에 저장한다.
void cGomoku::saveBoard(int stone)
{
	pDraw()->printData(x, y, stone);
	arrBoard[y][x] = stone;
	undoSet();
}

void cGomoku::undoSet()
{
        // 마지막으로 착수된 돌의 좌표 lx, ly
	lx = x;
	ly = y;

        // 마지막으로 착수된 돌이 업데이트 되었으니
        // 무르기 가능여부도 다시 가능으로 업데이트
	undoflag = true;
}

int cGomoku::undo()
{
        // 이미 한 수 무른적이 있다면 경고 메시지 출력
	if (!undoflag) return NOTUNDO;
        
        // 그렇지 않다면 마지막으로 착수한 돌의 좌표에
        // 선을 다시 그려 돌을 지워내고
        // 무르기 사용가능 여부를 묻는 undoflag를 다시 거짓으로 변경
	pDraw()->printData(lx, ly, LINE);
	arrBoard[ly][lx] = LINE;
	undoflag = false;

	return CHANGE;
}
~~~