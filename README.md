# REVERSING-A-STRING-IN-C-LANGUAGE
The program takes an input string from the user and reverses it using basic concepts of C programming such as:  Character arrays (char[])  Loops (for/while)  String handling  It showcases how strings are stored in memory and how to manipulate them character by character without using advanced libraries.  
#include <stdio.h>
#include <string.h>
#include <conio.h>   // for clrscr() and getch()

int main() {
    FILE *fp;
    char line[200], word[100];
    int i;

    clrscr();

    
    printf("Enter a sentence: ");
    gets(line);  

    
    fp = fopen("INPUT.TXT", "w");
    if (fp == NULL) {
        printf("Error creating file!\n");
        return 1;
    }
    fprintf(fp, "%s\n", line);
    fclose(fp);

  
    fp = fopen("INPUT.TXT", "r");
    if (fp == NULL) {
        printf("Error opening file!\n");
        return 1;
    }

    printf("\nReversed words:\n");

    while (fscanf(fp, "%s", word) == 1) {
        int len = strlen(word);
        for (i = len - 1; i >= 0; i--) {
            putchar(word[i]);
        }
        putchar(' ');
    }

    fclose(fp);

    getch();
    return 0;
}

