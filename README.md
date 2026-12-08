#include <stdio.h>
int main()
{

    int M;
    printf("Please enter your id's first digit :");
    scanf("%d", &M);
    int N;
    printf("Please enter your id's second digit :");
    scanf("%d", &N
    printf("So your id is : %d%d\n", M, N);
    int A = M + 3;
    int B = N + 2;
    float dis;
    float total = (A * 90) + (B * 60);

    printf("Number of Late Books A: %d\n", A);
    printf("Number of Photocopy Bundles B: %d\n", B);

    printf("Prices of Late Books = %d\n", A * 90);
    printf("Price of Photocopy Bundles = %d\n", B * 60);

    printf("Total Bill : %.1f\n", total);
    /*Ekhane conditions diye disi amount er upor depend kore auto discount dibe */
    if (total > 1000)
    {
        printf("Discount : 0.2\n");
        dis = 0.2;
    }
    else if (total >= 500)
    {
        printf("Discount : 0.12\n");
        dis = 0.12;
    }
    else if (total < 500)
    {
        printf("Discount : 0.06\n");
        dis = 0.04;
    }

    printf("Discounted amount = %.2f\n", dis * total);
    printf("Final amount to pay = %.2f\n", total - total * dis);

    return 0;
}
