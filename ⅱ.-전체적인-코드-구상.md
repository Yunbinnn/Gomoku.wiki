## 클래스

게임의 규칙관리와 여러 상태들을 판단하기 쉽게하기위해
C++의 클래스 기능을 사용하여 작업하게 되었습니다.

### 1. cDraw 클래스 선언

<p>cDraw 클래스는 오목에서 보이는 대부분의 것들을 담당합니다.<br/>
오목판을 시각화하여 그려주고, 돌의 착수, 오목룰에 해당하는<br/> 
금수 자리를 체크했을 때의 경고 메시지 출력, 게임이 진행되는 시간 타이머와<br/>
게임 종료 시 한번 더 하겠냐는 메시지의 출력 등 보이는 것들 대부분을 담당합니다.</p> 

<p>따라서 매번 시각 효과가 바뀔 때 마다 이 클래스의 함수를 사용하기 때문에<br/>
메모리 효율을 위하여 싱글톤 패턴을 사용하기위해 getInstance라는 함수를<br/> 
#define 지시자를 통하여 매크로로 지정하였습니다.</p>

~~~
/*-------------------------화면을 그려줄 Draw 클래스--------------------------*/
class cDraw
{
private:
	cDraw();
	~cDraw() { ; }
	// 게임보드의 첫 생성 시작 위치
	int nX, nY;

public:
	static cDraw* getInstance();
	int getLineNumber(int x, int y);
	void printData(int& x, int& y, int type);
	void printNum();
	void drawTime(time_t sec);
	void showMsg(int msg);
	void errMsg(int msg);
	bool endMsg(int stone);
	void CursorView(char show);
	void gotoxy(int x, int y);
	void SetColor(int color);
	void SetColor(int color, int bgcolor);
	void infoKey();
};

// singleton 사용을 위한 매크로
#define pDraw cDraw::getInstance

cDraw* cDraw::getInstance()
{
	static cDraw draw;
	return &draw;
}
~~~

### 2. 렌주룰 클래스 선언

<p>해당 클래스 에서는 오목의 가장 기본이 되는 룰(오목을 달성 시 승리),<br/>
그리고 흑이 선 수를 두게 되었을 때 가지게 되는 이점을 어느정도 상쇄 시키기 위한<br/>
제약을 가지게 만드는 렌주룰 규칙들을 함수로 만들어 작동하도록 만들었습니다.</p>

~~~
/*-------------------------------렌주룰 클래스-------------------------------*/
class cRenjuRule
{
private:
	int nBoard[SIZE + 2][SIZE + 2];

public:
	cRenjuRule();
	virtual ~cRenjuRule() { ; }

	void SetBoard(int(*arr)[SIZE + 2]);
	bool IsFive(int x, int y, int nStone);
	bool IsSix(int x, int y, int nStone);
	bool IsFour(int x, int y, int nStone, int nDir);
	int IsOpenFour(int x, int y, int nStone, int nDir);
	bool IsOpenThree(int x, int y, int nStone, int nDir);
	bool IsDoubleThree(int x, int y, int nStone);
	bool IsDoubleFour(int x, int y, int nStone);

private:
	void SetStone(int x, int y, int nStone);
	void GetDirTable(int& x, int& y, int nDir);
	bool IsFive(int x, int y, int nStone, int nDir);
	bool IsEmpty(int& x, int& y, int nStone, int i);
	bool IsForbidden(int x, int y, int nStone);
	int GetStoneCount(int x, int y, int nStone, int nDir);
};
~~~
### 3. Gomoku 클래스 선언

<p>이 클래스에서는 오목판의 관리, 착수, 룰 검사, 커서 표시 등<br/>
오목 게임의 핵심 기능들을 담당하고 있습니다.</p>

~~~
/*--------------------오목 게임 구성을 위한 Gomoku 클래스---------------------*/
class cGomoku
{
protected:
	static int arrBoard[SIZE + 2][SIZE + 2];
	static int x, y;

	// 마지막 착수 지점
	static int lx, ly;

	// 한수 물리기 위한 플래그 변수
	static bool undoflag;

	// 커서의 깜빡임을 구현하기 위한 시간
	static time_t t1, t2;

	cRenjuRule renjurule;

	bool isOccupy();
	void undoSet();
	void drawBoard();
	void saveBoard(int stone);
	void setXY(int ax, int ay);

public:
	cGomoku();
	virtual ~cGomoku() { ; }

	void setBoard(int x, int y);
	void cursorView(int x, int y);
	void initGomoku();
	void initBoard();
	int undo();

	virtual int placement(int ax, int ay, int stone);
};
~~~
### 4. 흑돌을 따로 관리하기 위한 클래스 선언

<p>이 클래스는 위 cGomoku 클래스를 상속받아 검은돌만 따로<br/> 
렌주룰 규칙을 적용하여 제약을 주기위한 목적으로 만들어졌습니다.</p>

~~~
/*--------------------검은 돌 상태를 클해스 단위로 따로 체크-------------------*/
/*-------렌주룰은 검은 돌만 적용 되기 때문에 별도의 클래스로 분리 하였다.--------*/
class cBlackStone : public cGomoku
{
public:
	cBlackStone();
	~cBlackStone() { ; }

	virtual int placement(int ax, int ay, int stone);
};
~~~
### 5. 게임 클래스 선언

<p>게임의 흐름관리를 제어하는 클래스입니다.<br/>
주로 플레이어 착수 턴, 턴 전환을 관리하고,<br/>
게임 진행 시간 타이머 또한 이 클래스 내부에서 작동합니다.</p>

<p>그리고, 게임의 진행이 끝난 후 게임 초기화도 이곳에서 하고<br/>
무승부의 확인 유무와 키의 입력도 전부 이곳에서 받습니다.<br/>
따라서 앞서 설명드린 클래스를 전부 활용하여 이 클래스에<br/>
눌러담아 게임의 진행을 이뤄내는 방식입니다.</p>

~~~
/*-----------------전체적인 오목의 진행을 전담하는 Game 클래스-----------------*/
class cGame
{
private:
	// t1 : 1초마다 화면에 시간을 표시해주기 위한 변수
	// 매초마다 초기화를 해줌
	// t2 : 게임이 시작 될 떄 초기화 하여
	// 게임이 종료될 때까지 유지하면서 기준시간이 된다.
	time_t t1, t2;

	// 현재 착수 할 돌
	int curStone;

	// gomoku의 x, y와 같은 좌표를 유지한다.
	int x, y;

	// 무승부를 알기 위해서는 변수가 많이 필요하다.
	// 누군가 pass를 하면 passTrigger가 On상태가 된다.
	// 그럼 passCounter가 시작되고
	// 연속으로 백돌과 흑돌이 연속으로 눌렀는지,
	// 아니면 한쪽 돌만 연속으로 pass한 것인지
	// 판단하기 위하여 stoneState는 배열을 사용한다.
	bool passTriggerOn;
	int passCount;
	int stoneState[2] = { 0, };

	cGomoku white;
	cBlackStone black;

	cGomoku* pGomoku[2];

	bool checkTie();
	void drawTime();
	void initGame();
	void changeStone();
	int getKey();
	int checkKey();

public:
	cGame();
	~cGame() { ; }

	bool playGame();
};
~~~