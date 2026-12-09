# BPS-ssp
/*BPS ssp code*/
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int limit, random, guess;

    srand(time(0));

    printf("Enter the limit: ");
    scanf("%d", &limit);

    random = rand() % limit + 1;

    printf("\nGuess a number between 1 and %d\n", limit);

    do {
        printf("Enter your guess: ");
        scanf("%d", &guess);

        if (guess > random) {
            printf("Too High! Try Again.\n");
        } else if (guess < random) {
            printf("Too Low! Try Again.\n");
        } else {
            printf("Congratulations! You guessed it!\n");
        }
    } while (guess != random);

    return 0;
}