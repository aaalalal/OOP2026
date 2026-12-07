## 1. 10x10 텍스트 직각삼각형 네가지 프로그램 작성

```c
#include <stdio.h>

int main(void)
{
    for (int i = 1; i <= 10; i++)
    {
        for (int j = 1; j <= i; j++)
            printf("#");
        for (int j = i; j <= 10; j++)
            printf(" ");

        for (int j = 1; j <= 11 - i; j++)
            printf("#");
        for (int j = 11 - i; j <= 10; j++)
            printf(" ");

        for (int j = 1; j <= i; j++)
            printf("#");
        for (int j = i; j <= 10; j++)
            printf(" ");

        for (int j = 1; j <= 11 - i; j++)
            printf("#");

        printf("\n");
    }

    return 0;
}
```
![실행 결과](Homework/1.png)


## 2. 피보나치수열 20번째 까지 



```c
#include <stdio.h>

int main(void)
{
    int a = 1, b = 1, c;

    for (int i = 1; i <= 20; i++)
    {
        printf("%d ", a);

        c = a + b;
        a = b;
        b = c;
    }

    return 0;
}
```
![실행 결과](Homework/2.png)

## 3. 황금비율계산 20번째 까지 

```c
#include <stdio.h>

int main(void)
{
    int a = 1, b = 1, c;
    double ratio;

    for (int i = 1; i <= 20; i++)
    {
        c = a + b;

        if (i >= 2)
        {
            ratio = (double)c / b;
            printf("%d/%d = %.3f\n", c, b, ratio);
        }

        a = b;
        b = c;
    }


    return 0;
}
```
![실행 결과](Homework/3.png)

## 4. 구구샘표 만들기 

```c
#include <stdio.h>

int main(void)
{
    for (int i = 1; i <= 9; i++)
    {
        for (int j = 1; j <= 9; j++)
        {
            printf("%d*%d=%d ", j, i, j * i);
        }

        printf("\n");
    }

    return 0;
}
```
![실행 결과](Homework/4.png)

## 5. 원주율 계
```c
#include <stdio.h>

int main(void)
{
    double pi = 0.0;
    int n = 1000;

    for (int i = 0; i < n; i++)
    {
        if (i % 2 == 0)
            pi += 4.0 / (2 * i + 1);
        else
            pi -= 4.0 / (2 * i + 1);
    }

    printf("pi = %.10f\n", pi);

    return 0;
}

```
![실행 결과](Homework/5.png)

## 6. 이항정리 계수구하기
```c
#include <stdio.h>

int main(void)
{
    int n = 7;

    for (int i = 0; i < n; i++)
    {
        int value = 1;

        for (int j = 0; j <= i; j++)
        {
            printf("%d ", value);
            value = value * (i - j) / (j + 1);
        }

        printf("\n");
    }

    return 0;
}
```
![실행 결과](Homework/6.png)

## 7. 소팅(sorting)알고리즘 - selection sorting

```c

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void)
{
    int data[20];

    srand(time(NULL));

    for (int i = 0; i < 20; i++)
        data[i] = rand() % 100;

    for (int i = 0; i < 20; i++)
    {
        int min = i;

        for (int j = i + 1; j < 20; j++)
        {
            if (data[j] < data[min])
                min = j;
        }

        int temp = data[i];
        data[i] = data[min];
        data[min] = temp;
    }

    for (int i = 0; i < 20; i++)
        printf("%d ", data[i]);

    return 0;
}
```
![실행 결과](Homework/7.png)


## 8. 국영수과학성적 

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void)
{
    int score[3][4];
    int sum;

    srand(time(NULL));

    for (int i = 0; i < 3; i++)
    {
        sum = 0;

        for (int j = 0; j < 4; j++)
        {
            score[i][j] = rand() % 101;
            sum += score[i][j];
        }

        printf("%d %d %d %d %d\n",
               i + 1,
               score[i][0],
               score[i][1],
               score[i][2],
               score[i][3]);

        printf("sum = %d\n", sum);
    }

    return 0;
}
```
![실행 결과](Homework/8.png)

## 10. 도수분포표만들기 


```java
public class Histogram {

    public static void main(String[] args) {

        int array_count, max_value, bin_size, display_scale, hist_size;

        if (args.length != 4)
            return;

        array_count = Integer.parseInt(args[0]);
        max_value = Integer.parseInt(args[1]);
        bin_size = Integer.parseInt(args[2]);
        display_scale = Integer.parseInt(args[3]);

        hist_size = max_value / bin_size;

        int[] arr = new int[array_count];
        int[] hist = new int[hist_size];

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int)(Math.random() * max_value);
        }

        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }

        System.out.println();

        for (int i = 0; i < array_count; i++) {
            hist[arr[i] / bin_size]++;
        }

        for (int i = 0; i < hist_size; i++) {

            System.out.print((i * bin_size) + "~" + ((i + 1) * bin_size - 1) + "\t");

            for (int j = 0; j < hist[i] / display_scale; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```
![실행 결과](Homework/10.png)

## 11. 산술평균(arithmetic), 기하평균(geometric), 조화평균(harmonic), 중앙값(median) 계산하기


```java
import java.util.Arrays;

public class Mean {

    public static void main(String[] args) {

        int array_count;

        if (args.length != 1)
            return;

        array_count = Integer.parseInt(args[0]);

        int[] arr = new int[array_count];

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int)(Math.random() * 100) + 1;
        }

        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }

        System.out.println();

        double sum = 0;

        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
        }

        double arithmetic = sum / array_count;

        double product = 1;

        for (int i = 0; i < array_count; i++) {
            product *= arr[i];
        }

        double geometric = Math.pow(product, 1.0 / array_count);

        double reciprocalSum = 0;

        for (int i = 0; i < array_count; i++) {
            reciprocalSum += 1.0 / arr[i];
        }

        double harmonic = array_count / reciprocalSum;

        Arrays.sort(arr);

        double median;

        if (array_count % 2 == 1) {
            median = arr[array_count / 2];
        } else {
            median = (arr[array_count / 2 - 1] + arr[array_count / 2]) / 2.0;
        }

        System.out.printf("arithmetic mean = %f\n", arithmetic);
        System.out.printf("geometric mean = %f\n", geometric);
        System.out.printf("harmonic mean = %f\n", harmonic);
        System.out.printf("median = %f\n", median);
    }
}
```
![실행 결과](Homework/11.png)

## 13. 계산기 프로그램

```java
import java.util.Scanner;

public class miniCalculator {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        while (true) {

            String inputString = scanner.nextLine();

            if (inputString.equals("exit"))
                break;

            String[] arrOfStr = inputString.split(" ");

            double result = Double.parseDouble(arrOfStr[0]);

            for (int i = 1; i < arrOfStr.length; i += 2) {

                String operator = arrOfStr[i];
                double number = Double.parseDouble(arrOfStr[i + 1]);

                if (operator.equals("+")) {
                    result += number;
                }
                else if (operator.equals("-")) {
                    result -= number;
                }
                else if (operator.equals("*")) {
                    result *= number;
                }
                else if (operator.equals("#")) {
                    result *= number;
                }
                else if (operator.equals("/")) {
                    result /= number;
                }
            }

            System.out.println(result);
        }

        scanner.close();
    }
}
```
![실행 결과](Homework/13.png)

## 14. 도수분표표와 산술평균, 기하평균, 조화평균, 중앙값을 구하는 클래스를 구현하시오
```java


public class Main {
    int num[];

    Main(int num[]) {
        this.num = num;
    }

    double getTotal() {
        double sum = 0;
        for (int i = 0; i < num.length; i++)
            sum += num[i];
        return sum;
    }

    double getArithmaticMean() {
        return getTotal() / num.length;
    }

    double getHarmonicMean() {
        double sum = 0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0)
                return 0;
            sum += 1.0 / num[i];
        }
        return num.length / sum;
    }

    double getGeometricMean() {
        double product = 1.0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0)
                return 0;
            product *= num[i];
        }
        return Math.pow(product, 1.0 / num.length);
    }

    int getMedian() {
        sorting();
        int mid = num.length / 2;

        if (num.length % 2 == 1)
            return num[mid];
        else
            return (num[mid - 1] + num[mid]) / 2;
    }

    void sorting() {
        for (int i = 0; i < num.length - 1; i++) {
            for (int j = i + 1; j < num.length; j++) {
                if (num[i] > num[j]) {
                    int temp = num[i];
                    num[i] = num[j];
                    num[j] = temp;
                }
            }
        }
    }

    void drawHistogram(int start, int end, int binCount, int scale) {
        int binSize = (end - start) / binCount;
        int count[] = new int[binCount];

        for (int i = 0; i < num.length; i++) {
            if (num[i] >= start && num[i] < end) {
                int index = (num[i] - start) / binSize;
                count[index]++;
            }
        }

        for (int i = 0; i < binCount; i++) {
            int low = start + i * binSize;
            int high = low + binSize - 1;

            System.out.printf("%2d~%2d : ", low, high);

            for (int j = 0; j < count[i] / scale; j++)
                System.out.print("#");

            System.out.println();
        }
    }

    void display() {
        System.out.printf("%3d :", num.length);
        for (int i = 0; i < num.length; i++)
            System.out.printf("%3d ", num[i]);
        System.out.println();
    }

    public static void main(String[] args) {
        int size = 100;
        int data[] = new int[size];

        for (int i = 0; i < size; i++)
            data[i] = (int)(Math.random() * 100);

        Main obj = new Main(data);

        obj.display();

        System.out.printf("Arithmetic Mean : %5.2f\n",
                          obj.getArithmaticMean());
        System.out.printf("Geometric Mean : %5.2f\n",
                          obj.getGeometricMean());
        System.out.printf("Harmonic Mean : %5.2f\n",
                          obj.getHarmonicMean());
        System.out.printf("Median : %d\n", obj.getMedian());

        obj.drawHistogram(0, 100, 10, 1);
    }
}

```
![실행 결과](Homework/14.png)
![실행 결과](Homework/15.png)
![실행 결과](Homework/16.png)
![실행 결과](Homework/17.png)
![실행 결과](Homework/18.png)


## 15. 2048 게임
```c
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define N 4

static int merge_line(int line[N]) {
    int numbers[N], count = 0, write = 0, points = 0;
    for (int i = 0; i < N; i++) {
        if (line[i] != 0) numbers[count++] = line[i];
    }
    for (int i = 0; i < count; i++) {
        int value = numbers[i];
        if (i + 1 < count && value == numbers[i + 1]) {
            value *= 2;
            points += value;
            i++;
        }
        line[write++] = value;
    }
    while (write < N) line[write++] = 0;
    return points;
}

static int move(int board[N][N], char key, int *score) {
    int changed = 0;
    for (int n = 0; n < N; n++) {
        int *cells[N], line[N];
        for (int i = 0; i < N; i++) {
            switch (key) {
                case 'a': cells[i] = &board[n][i]; break;
                case 'd': cells[i] = &board[n][N-1-i]; break;
                case 'w': cells[i] = &board[i][n]; break;
                case 's': cells[i] = &board[N-1-i][n]; break;
                default: return 0;
            }
            line[i] = *cells[i];
        }
        *score += merge_line(line);
        for (int i = 0; i < N; i++) {
            if (*cells[i] != line[i]) changed = 1;
            *cells[i] = line[i];
        }
    }
    return changed;
}

static void add_tile(int board[N][N]) {
    int *empty[N*N], count = 0;
    for (int r = 0; r < N; r++)
        for (int c = 0; c < N; c++)
            if (board[r][c] == 0) empty[count++] = &board[r][c];
    if (count > 0) {
        int index = rand() % count;
        *empty[index] = (rand() % 10 == 0) ? 4 : 2;
    }
}

static int can_move(int board[N][N]) {
    for (int r = 0; r < N; r++) {
        for (int c = 0; c < N; c++) {
            int value = board[r][c];
            if (value == 0) return 1;
            if (r+1 < N && value == board[r+1][c]) return 1;
            if (c+1 < N && value == board[r][c+1]) return 1;
        }
    }
    return 0;
}

int main(void) {
    int board[N][N] = {0}, score = 0;
    srand((unsigned)time(NULL));
    add_tile(board);
    add_tile(board);

    while (1) {
        int won = 0;
        printf("\nScore: %d\n", score);
        for (int r = 0; r < N; r++) {
            for (int c = 0; c < N; c++) {
                if (board[r][c] == 0) printf("%5s", ".");
                else printf("%5d", board[r][c]);
                if (board[r][c] == 2048) won = 1;
            }
            putchar('\n');
        }
        if (won) { puts("2048! You win!"); break; }
        if (!can_move(board)) { puts("Game over!"); break; }

        char input[80], key, extra;
        printf("W/A/S/D + Enter (Q: quit)> ");
        fflush(stdout);
        if (!fgets(input, sizeof input, stdin)) break;
        if (sscanf(input, " %c %c", &key, &extra) != 1) continue;
        key = (char)tolower((unsigned char)key);
        if (key == 'q') break;
        if (move(board, key, &score)) add_tile(board);
    }
    return 0;
}
```
![실행 결과](Homework/19.png)

![Homework_image](Homework/image.jpg)


