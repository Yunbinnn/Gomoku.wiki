### 금수 함수
~~~ 
// 렌주룰 규칙 함수들을 전부 받아와
// 하나라도 참이라면 금수 자리로 체크하고 메시지 박스를 띄우게 된다.
bool cRenjuRule::IsForbidden(int x, int y, int nStone)
{
	if (IsDoubleFour(x, y, nStone)) return true;
	else if (IsDoubleThree(x, y, nStone)) return true;
	else if (IsSix(x, y, nStone)) return true;
	else return false;
}
~~~