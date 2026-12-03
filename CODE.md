    #include <stdio.h>
    int main()         
         {
       int num[8];
    int i,j,n1,remove,k;

    printf("Enter 8 numbers:\n");
    for(i=0;i<8;i++)
        {
            scanf("%d",&num[i]);
        }
    for(i=0;i<7;i++)
        {
 
            for(j=0;j<7-i;j++)
                {
                    if(num[j]>num[j+1])
                    {
                        n1 = num[j];
                  num[j] = num[j+1];
                    num[j+1] = n1;
                    }
                }
        }

    printf("\n Sorted Array:\n");
    for(i=0;i<8;i++)
        {
            printf("%d\t",num[i]);
        }
 
    printf("\n Enter a number\n");
    scanf("%d",&remove);
    k = 0;
        for(i=0;i<8;i++)
        {
   
            if(num[i] != remove)

          {
            
                num[k] = num[i];
                k++;
            }
            
        }
    printf("\n The sorted removed array is \n");
    for(i=0;i<k;i++)
        {
            printf("%d\t",num[i]);
        }
    return(0);
}
