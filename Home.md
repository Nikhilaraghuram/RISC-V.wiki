# Recursive Method Example:

## Sorting Example

```c
 const m=20;
 void main(void) {
   int N,i;
   int X[m], y[m];
   // enter the N Value
   for (i=0; i<N; i++)
    //enter the Number of integers 
   
   sort ( X, Y, N) ;          //calling the sort function
  }

  void sort( int A[], int B[], int n) {
   int A1[m], A2[m];
   int n1, n2;
   if( n ==1) B[0] = A[0];
   else {
       n1 = n/2 ;
       n2 = n-n1;
       merge ( A1, A2, B, n1, n2);  //calling merge function
  }

  void merge ( int P[], int Q[], int R[], int p, int q) {
   int i,j,k;
   i = j = k = 0;
   while ( i<p && j<q)
     if( P[i] < Q[j]) R[k++] = P[i++];
     else R[k++] = Q[j++];
   while ( i<p) R[k++] = P[i++];
   while ( j<q) R[k++] = Q[j++];
}
```  
## RISC-V code:

```sv

```  
