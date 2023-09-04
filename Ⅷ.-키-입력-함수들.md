## 입력 체크
<p>각각의 키들을 입력받아 오목을 두는 커서가 동작하여<br/>
이동할 수 있도록 구현하였고, 스페이스 바는 입력 시<br/>
공백이 입력되는 것과 같기에 저렇게 표현하여 입력을 받았습니다.</p> 

<p>또한 돌이 착수 된 이후 커서가 그 자리에<br/>
남아 있는것 처럼 보이기 위해 x와 y에 각각 이동할때 받았던<br/>
방향 만큼의 값들을 더해주어 해당위치에 커서를 다시 재생성합니다.</p> 

~~~
int cGame::getKey()
{
	int ch = _getch();
	if (ch == 0 || ch == 0xE0) ch = _getch();

	return ch;
}
~~~
~~~
int cGame::checkKey()
{
	int ch, dx, dy;;

	if (_kbhit()) ch = getKey();
	else return 0;

	dx = dy = 0;
	switch (ch)
	{
	case UP: --dy; break;
	case DOWN: ++dy; break;
	case LEFT: --dx; break;
	case RIGHT: ++dx; break;

	case DEL: return PASS;
	case ESC: return FINISH;
	case ' ': return pGomoku[curStone]->placement(x, y, curStone);
	case 'u':
	case 'U': return pGomoku[curStone]->undo();
	default: break;
	}
	pGomoku[curStone]->setBoard(x, y);
	y += dy;
	x += dx;
	pDraw()->printData(x, y, CURSOR);

	return 0;
}
~~~