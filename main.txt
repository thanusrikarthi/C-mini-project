#include <stdio.h>

int main()
{
    int choice = 0;
    float temp, result;
jj
    printf("1. Celsius to Fahrenheit\n");
    printf("2. Fahrenheit to Celsius\n");
    printf("Enter your choice: ");
    scanf("%d", &choice);

    if (choice == 1)
    {
        printf("Enter temperature in Celsius: ");

        if (scanf("%f", &temp) == 1)
        {
            result = temp * ((float)9 / 5) + 32;
            printf("Temperature in Fahrenheit = %.2f\n", result);
        }
        else
        {
            printf("Invalid temperature\n");
        }
    }
    else if (choice == 2)
    {
        printf("Enter temperature in Fahrenheit: ");

        if (scanf("%f", &temp) == 1)
        {
            result = (temp - 32) * ((float)5 / 9);
            printf("Temperature in Celsius = %.2f\n", result);
        }
        else
        {
            printf("Invalid temperature\n");
        }
    }
    else
    {
        printf("Invalid choice\n");
    }

    return 0;
}