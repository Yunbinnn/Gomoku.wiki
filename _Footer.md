~~~
// 바둑판을 그려내는 함수 (19x19)
void drawInit()
{
	gotoxy(0, 0); // 콘솔 창 기준 (0, 0) 좌표 부터 바둑판 생성 시작

	// 2중 for문을 활용하여 2차원 배열의 맵 생성
	for (int i = 0; i < MAX_MAP; i++)
	{
		for (int j = 0; j < MAX_MAP; j++)
		{
			gotoxy(j, i); // if문 필터를 통해 (j, i)좌표에 조건에 해당하는 기호 생성

			if (i == 0) // (0, j) 
			{
				if (j == 0)
					printf("┌"); // (0, 0) 에 ┌ 기호 생성
				else if (j == MAX_MAP - 1)
					printf("┐"); // (0, 18) 에 ┐ 기호 생성
				else
					printf("┬"); // 나머지 (0, j)좌표에는 ┬기호 생성 ex) ┬┬┬┬┬┬┬┬┬┬┬┬
			}
			else if (j == 0)
			{
				if (i == MAX_MAP - 1)
					printf("└"); // (18, 0)좌표에 └ 기호 생성
				else
					printf("├"); // (18, 0) 좌표를 제외한 나머지 구간 (i, 0) 좌표 구간에 ├ 기호 생성 
			}			     // else if문으로 걸러서 들어오기 때문에 (0, 0)좌표에도 ├ 기호가 생성되지 않음 
			else if (j == MAX_MAP - 1) // 제일 오른쪽 끝 행
			{
				if (i == MAX_MAP - 1)
					printf("┘"); // (18, 18) 좌표에 ┘ 기호 생성
				else
					printf("┤");
			}
			else if (i == MAX_MAP - 1)
			{
				printf("┴");
			}
			else
				printf("┼");
		}
		printf("\n");
	}

	for (int i = 0; i < MAX_MAP; i++)
	{
		gotoxy(MAX_MAP, i);
		printf("%d", i + 1);    // 각 바둑판 끝자락 행,열에 좌표로 시각화 시킬
		gotoxy(i, MAX_MAP);	// 문자들과 숫자들을 생성해주어 좌표 입력을 명확하게 함
		printf("%c", i + 'A');
	}

	gotoInput(); // 커서의 위치를 입력 칸으로 이동
	printf("fin.");
}
~~~