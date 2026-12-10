#include <stdio.h>

struct Player
{
    char name[50];
    int score;
};

int main()
{
    struct Player p;
    int answer, i, start;

    int correct[5] = {2, 3, 2, 4, 4};

    char questions[5][100] =
    {
        "Which language is used for system programming?",
        "Which function is used to print output in C?",
        "Which symbol is used for address?",
        "Which loop executes at least once?",
        "Which header file is used for printf()?"
    };

    char options[5][4][50] =
    {
        {"Python", "C", "HTML", "CSS"},
        {"scanf()", "gets()", "printf()", "puts()"},
        {"*", "&", "#", "@"},
        {"for", "while", "if", "do-while"},
        {"stdlib.h", "string.h", "math.h", "stdio.h"}
    };

    printf("====================================\n");
    printf("       WELCOME TO QUIZ GAME         \n");
    printf("====================================\n");

    printf("\n===== INSTRUCTIONS =====\n");
    printf("1. The quiz contains 5 questions.\n");
    printf("2. Each question has 4 options.\n");
    printf("3. Enter the option number (1-4).\n");
    printf("4. Each correct answer gets 1 mark.\n");
    printf("5. Wrong answers get 0 marks.\n");
    printf("6. Your final score will be displayed.\n");

    printf("\nEnter 1 to Start Game: ");
    scanf("%d", &start);

    if(start == 1)
    {
        p.score = 0;

        printf("\nEnter Player Name: ");
        scanf("%49s", p.name);

        printf("\n===== GAME STARTED =====\n");

        for(i = 0; i < 5; i++)
        {
            printf("\nQ%d. %s\n", i + 1, questions[i]);

            for(int j = 0; j < 4; j++)
            {
                printf("%d. %s\n", j + 1, options[i][j]);
            }

            printf("Enter your answer: ");
            scanf("%d", &answer);

            if(answer == correct[i])
            {
                printf("Correct Answer!\n");
                p.score++;
            }
            else
            {
                printf("Wrong Answer!\n");
            }
        }

        printf("\n===== FINAL RESULT =====\n");
        printf("Player Name: %s\n", p.name);
        printf("Score: %d / 5\n", p.score);

        if(p.score == 5)
            printf("Excellent!\n");
        else if(p.score >= 3)
            printf("Good!\n");
        else
            printf("Try Again!\n");

        FILE *fp = fopen("quiz_result.txt", "a");

        if(fp != NULL)
        {
            fprintf(fp, "Name: %s | Score: %d/5\n",
                    p.name, p.score);
            fclose(fp);

            printf("Result saved successfully!\n");
        }
    }
    else
    {
        printf("\nGame exited.\n");
    }

    return 0;
}


