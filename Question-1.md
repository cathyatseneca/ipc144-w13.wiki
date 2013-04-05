What is the EXACT output of the following program? (8 marks)

    #include <stdio.h>
    #define SIZE 4
    
    void f1(int arr1[],int arr2[],int size);
    void print_it_out(int arr[],int size);
    
    int main(void){
      int A[SIZE]={4,6,2,8};
      int B[SIZE]={5,3,6,7};
    
      print_it_out(A,SIZE);
      print_it_out(B,SIZE);
    
      f1(A,B,SIZE);
      print_it_out(A,SIZE);
      print_it_out(B,SIZE);
    }
    void f1(int arr1[],int arr2[],int size){
      int i;
      for (i=0;i<size;i++){
        if (arr1[i] > arr2[i])
          arr1[i]=arr1[i]-arr2[i];
        else
          arr2[i]=arr2[i]+arr1[i];
      } 
    }
    
    void print_it_out(int arr[],int size){
      int i;
      for (i=0;i<size;i++){
        printf("%d ",arr[i]);
      }
      printf("\n");
    }

 
* [[Question 1]]
* [[Question 2]]
* [[Question 3]]
