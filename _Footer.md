
![image](https://github.com/Yunbinnn/Gomoku/assets/139340918/32947212-bf11-4f3c-9b9f-ec648b8b6555)


~~~	
        // 2중 for문을 활용하여 2차원 배열의 맵 생성
	for (int i = 0; i < MAX_MAP; i++)
	{
		for (int j = 0; j < MAX_MAP; j++)
		{
			gotoxy(j, i); // if문 필터를 통해 (j, i)좌표에 조건에 해당하는 기호 생성

			if (i == 0) // (0, j) 
			{
				if (j == 0) printf("┌"); // (0, 0) 에 ┌ 기호 생성
				else if (j == MAX_MAP - 1) printf("┐"); // (0, 18) 에 ┐ 기호 생성
				else printf("┬"); // 나머지 (0, j)좌표에는 ┬기호 생성 ex) ┬┬┬┬┬┬┬┬┬┬┬┬
			}
		}
		printf("\n"); // 하나의 행이 끝나면 다음 열로 넘어가서 처음부터 출력
	}
~~~