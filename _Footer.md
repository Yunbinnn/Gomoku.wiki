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
                        ... 위와 비슷한 else if문들의 반복
		}
		printf("\n"); // 하나의 행이 끝나면 다음 열로 넘어가서 처음부터 출력
	}

        // 각 바둑판 끝자락 행,열들의 좌표들을 시각화할
        // 문자들과 숫자들을 생성해주어 좌표 입력을 명확하게 했습니다.
	for (int i = 0; i < MAX_MAP; i++)
	{
		gotoxy(MAX_MAP, i);
		printf("%d", i + 1);
		gotoxy(i, MAX_MAP);
		printf("%c", i + 'A');
	}

	gotoInput(); // 커서의 위치를 입력 칸으로 이동
	printf("fin.");
}
~~~