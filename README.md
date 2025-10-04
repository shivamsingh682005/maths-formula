# maths-formula
area of square, area of rectangle, area of triangle, greatest of three numbers

1 AREA OF SQUARE
#include<stdio.h>
int main(){
 int side,area_of_square;
 printf("enter the side length");
 scanf("%d" ,&side );
 area_of_square=side*side;
 printf("the area of the square is %d", area_of_square);
 return 0;
}




2 AREA OF RECTANGLE
#include<stdio.h>
int main(){
 int length,breadth,area_of_rectangle;
 printf("enter the  length");
 scanf("%d" ,&length );

 printf("enter the  breadth");
 scanf("%d" ,&breadth );
 area_of_rectangle=length*breadth;
 printf("the area of the rectangle is %d", area_of_rectangle);
 return 0;
}



3 AREA OF TRIANGLE
#include<stdio.h>
int main(){
 float base,height,area_of_triangle;
 printf("enter the base");
 scanf("%f" ,&base );

  printf("enter the height");
 scanf("%f" ,&height );
 area_of_triangle=0.5*base*height;
 printf("the area of the triangle is %f", area_of_triangle);
 return 0;
}



4 CIRCUMFERENCE OF CIRCLE
#include<stdio.h>
int main(){
float radius,circumference_of_circle;
printf("enter the radius of circle");
scanf("%f",&radius );
circumference_of_circle=3.14*2*radius;
printf("the circumference of the circle is %f", circumference_of_circle);
return 0;
}



5 GREATEST OF THREE NUMBERS
#include<stdio.h>
int main(){
int firstnum, secondnum, thirdnum, greatest;
printf("enter the firstnum");
scanf("%d", &firstnum);

printf("enter the secondnum");
scanf("%d", &secondnum);

printf("enter the thirdnum");
scanf("%d", &thirdnum);

greatest=((firstnum>secondnum)?(firstnum>thirdnum?firstnum:thirdnum):(secondnum>thirdnum?secondnum:thirdnum));

printf("the greatest number is %d\n", greatest);

return 0;

}



6 GREATEST OF THREE NUMBERS AND SUM OF REMAINING TWO NUMBERS
#include<stdio.h>
int main(){
   int firstnum, secondnum, thirdnum, greatest;
     printf("enter the firstnum");
     scanf("%d", &firstnum);

     printf("enter the secondnum");
     scanf("%d", &secondnum);

     printf("enter the thirdnum");
     scanf("%d", &thirdnum);
if (firstnum>secondnum&&firstnum>thirdnum)
{
     greatest=firstnum;
}
else if(secondnum>thirdnum)
{
     greatest=secondnum;
}
else
{
     greatest=thirdnum;
}

printf("the greatest number is %d" , greatest);

int sum;

if(greatest==firstnum)
{
sum = secondnum+thirdnum;
}
else if(greatest==secondnum)
{
sum = firstnum+thirdnum;
}
else
     sum = firstnum+secondnum;

printf("\nthe sum of remaining number is %d", sum);

return 0;

}




