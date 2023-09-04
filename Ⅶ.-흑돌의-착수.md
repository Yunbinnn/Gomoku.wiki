## 렌주룰을 적용 시킨 흑돌

<p>클래스 선언 소개 단계에서 말씀드렸듯이,<br/>
흑돌은 렌주룰이라는 특수 룰이 존재하기 때문에,<br/>
착수할 때 여러 규칙들의 검사과정을 거친 후에<br/> 
해당 돌이 착수단계에 이르게 됩니다.</p><br/> 

**해당 placement함수는 총 2개로 이루어져 있습니다.**<br/>

<p>그 이유는 cBlackStone클래스는 cGomoku클래스를 상속받아서 virtual(가상) 함수<br/>
placement를 override(재정의)하여 cBlackStone 클래스의<br/>
placement 함수에 추가적인 기능을 추가하게 된 것입니다.</p>

<p>이러한 방식으로 함수를 작성하게 되면 백돌은 아무런 제약없이<br/>
돌을 착수하는 함수를 사용할 수 있게되며,<br/><br/>
흑돌의 경우에는 추가적으로 렌주룰 규칙을 적용시켜 검사 후 해당 자리가 금수가 아닌지<br/>
반환값을 받아와 금수 체크를 함과 동시에 에러메시지를 출력하거나<br/>
오목으로 승리하였는지, 또는 아무런 규칙에도 해당되지않아 착수가 가능한지<br/>
여러가지 행동들을 할 수 있게 만들어 주는 것 입니다.</p>

~~~
// cGomoku 클래스의 백돌을 위한 착수 함수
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
~~~
// cBlackStone클래스의 흑돌의 렌주룰 규칙 반영을 위한 착수 함수
int cBlackStone::placement(int ax, int ay, int nStone)
{
	setXY(ax, ay);
	if (isOccupy()) return OCCUPIED;

	renjurule.SetBoard(arrBoard);
	if (renjurule.IsFive(x, y, nStone))
	{
		saveBoard(nStone);
		return FIVEMOK;
	}
	else if (renjurule.IsSix(x, y, nStone)) return SIXMOK;
	else if (renjurule.IsDoubleFour(x, y, nStone))  return DOUBLEFOUR;
	else if (renjurule.IsDoubleThree(x, y, nStone)) return DOUBLETHREE;

	saveBoard(nStone);
	return CHANGE;
}
~~~