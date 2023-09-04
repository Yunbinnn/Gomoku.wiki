## 매크로와 enum

~~~
#pragma region 키 입력 매크로 지정

#define BACK_SPACE 8
#define	ENTER      13
#define	ESC	   27
#define UP         72
#define DOWN       80
#define LEFT       75
#define RIGHT      77
#define DEL        83

#pragma endregion

// 각종 색깔들
enum {
	BLACK,			/*  0 : 검정 */
	DARK_BLUE,		/*  1 : 어두운 파랑 */
	DARK_GREEN,		/*  2 : 어두운 초록 */
	DARK_SKY_BLUE,	        /*  3 : 어두운 하늘 */
	DARK_RED,		/*  4 : 어두운 빨강 */
	DARK_VIOLET,	        /*  5 : 어두운 보라 */
	DARK_YELLOW,	        /*  6 : 어두운 노랑 */
	GRAY,			/*  7 : 회색 */
	DARK_GRAY,		/*  8 : 어두운 회색 */
	BLUE,			/*  9 : 파랑 */
	GREEN,			/* 10 : 초록 */
	SKY_BLUE,		/* 11 : 하늘 */
	RED,			/* 12 : 빨강 */
	VIOLET,			/* 13 : 보라 */
	YELLOW,			/* 14 : 노랑 */
	WHITE,			/* 15 : 하양 */
};

// 오목판의 크기
#define SIZE   15
#define CENTER ((SIZE + 2) / 2)
#define FINISH -1
#define TIED   2

// 오목판의 색상, 돌의 색상, 게임의 상태 등등
enum { BLACK_STONE, WHITE_STONE, CURSOR, BLACKWIN, WHITEWIN, TIE, LINE };
enum { OCCUPIED = 10, DOUBLETHREE, DOUBLEFOUR, SIXMOK, NOTUNDO, FIVEMOK, CHANGE, PASS };
enum { HIDE, SHOW };
~~~