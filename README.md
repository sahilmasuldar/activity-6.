
#include <stdio.h>

int main() {
    int student[100];
    char area[100][50];
    int n, i, found = 0;
    int search;
    printf("Enter how many student id numbers you want to store: ");
    scanf("%d", &n);


   for (i = 0; i < n; i++) {
        printf("\nEnter student id number %d: ", i + 1);
        scanf("%d", &student[i]);
      printf("Enter area/location: ");
        scanf("%s", area[i]);
    }

  printf("***************************************************\n");
    printf("\nEnter student id number to search: ");
    scanf("%d", &search);

   for (i = 0; i < n; i++) {
        if (student[i] == search) {
        printf("\n___________________________________________________________\n");
            printf("The location of student is found  :%s\n",area[i]);
            found = 1;
            break;
        }
    }

   if (found == 0) {
        printf("\n#############Student id number not found in directory. #############\n");
    }

  return 0;
}
