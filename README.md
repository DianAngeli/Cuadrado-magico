#include <stdio.h>
int main() 
{
    int n,i,j,fila,col,num,k,nuevaFila,nuevaCol;
    
    scanf("%d", &n);
    int m[n][n]; 

    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            m[i][j] = 0;
        }
    }
    fila = 0;    
    col = n / 2; 
    k=n*n;
    for (num = 1; num <= k; num++) {
        m[fila][col] = num;        
        
        nuevaFila = fila - 1;
        nuevaCol = col + 1;

        if (nuevaFila < 0) {
            nuevaFila = n - 1;
        }    
        if (nuevaCol == n) {
            nuevaCol = 0;
        }
        if (m[nuevaFila][nuevaCol] != 0) {
            fila = fila + 1;
        } else {
            fila = nuevaFila;
            col = nuevaCol;
        }
    }
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            printf("%d ", m[i][j]);
        }
        printf("\n");
    }
    return 0;
}
