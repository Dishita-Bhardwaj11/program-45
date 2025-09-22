# program-45
#include <stdio.h>

int main() {
    int n, i;
    float sum = 0.0, term;
    printf("Enter number of terms: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        term = (2.0 * i) / (4 * i - 1);
        sum += term;
    }
    printf("Approximate sum: %.2f\n", sum);
    return 0;
}
