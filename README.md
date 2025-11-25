Program 1 
import java.util.*;
public class MatrixAddition {
public static void main(String[] args) {
if (args.length < 1) {
System.out.println("Please provide the matrix order N
as a command-line argument.");
return;
}
int N = Integer.parseInt(args[0]);
int i,j;
int[][] A = new int[N][N];
int[][] B = new int[N][N];
int[][] R = new int[N][N];
Scanner sc = new Scanner(System.in);
System.out.println("Values for matrix A "+N+" X "+N);
for(i=0;i<N;i++)
for(j=0;j<N;j++)
A[i][j] = sc.nextInt();
System.out.println("Values for matrix B "+N+" X "+N);
for(i=0;i<N;i++)
for(j=0;j<N;j++)
B[i][j] = sc.nextInt();
for(i=0; i<N;i++)
for(j=0 ;j<N;j++)
R[i][j] = A[i][j] + B[i][j];
System.out.println("Matrix A:");
printMatrix(A);
System.out.println("\nMatrix B:");
printMatrix(B);
System.out.println("\nSum of Matrix A and B:");
printMatrix(R);
}

public static void printMatrix(int[][] matrix)
{
for (int[] row : matrix)
{
for (int val : row)
System.out.print(val + "\t");
System.out.println();
}
}
}


Program 2

import java.util.*;
class Stack {

private static final int MAX_SIZE = 3;
private int[] stackArray;
private int top;
public Stack()
{
stackArray = new int[MAX_SIZE];
top = -1;
}

public void push(int value)
{
if (top==(MAX_SIZE-1))
{
System.out.println("Stack full");
return;
}
stackArray[++top] = value;
}
public void pop()
{
if (top==-1)
{
System.out.println("Stack empty");
return;
}
System.out.println("TOS is "+ stackArray[top--]);
}
public void display()
{
if (top==-1)
{
System.out.println("Stack empty");
return;
}
System.out.println("Contents of stack are");
for(int i=top;i>=0;i--)
System.out.println(stackArray[i]);
}
}
public class Stack_simulation {
public static void main(String[] args) {
Stack st = new Stack();
Scanner sc = new Scanner(System.in);
for(;;)
{
System.out.println("1. Push\n2. Pop\n3. Display");
System.out.print("4. Exit\nChoice: ");
int ch=sc.nextInt();
switch(ch)
{
case 1: System.out.println("Enter element to

insert");

ch=sc.nextInt();
st.push(ch);
break;
case 2: st.pop(); break;
case 3: st.display(); break;
}
}
}
}


Program 3 

class Employee
{
private int id;
private String name;
private double salary;
public Employee(int id, String name, double salary)
{
this.id = id;
this.name = name;
this.salary = salary;
}
public void raiseSalary(double percent)
{
if (percent > 0)
salary += salary * percent / 100;
}
@Override
public String toString()
{
return "Employee ID: "+id+", Name: "+name+", "
+"Salary: "+String.format("%.2f", salary)+"\n";
}
}
public class Main {
public static void main(String[] args) {
Employee emp = new Employee(101, "Alice Johnson", 50000);
System.out.println("Before raise: \n" + emp);
emp.raiseSalary(10);
System.out.println("After 10% raise: \n" + emp);
}
}




Program 4


class Shape {
public void draw()
{ System.out.println("Drawing a shape"); }
public void erase()
{ System.out.println("Erasing a shape"); }
}
class Circle extends Shape {
@Override
public void draw()
{ System.out.println("Drawing a Circle"); }
@Override
public void erase()
{ System.out.println("Erasing a Circle"); }
}

class Triangle extends Shape {
@Override
public void draw()
{ System.out.println("Drawing a Triangle"); }
@Override
public void erase()
{ System.out.println("Erasing a Triangle"); }
}

class Square extends Shape {
@Override
public void draw()
{ System.out.println("Drawing a Square"); }
@Override
public void erase()
{ System.out.println("Erasing a Square"); }
}
public class Main
{
public static void main(String[] args)

{
Shape shape;
shape = new Circle();
shape.draw(); // Calls Circle's draw
shape.erase(); // Calls Circle's erase
System.out.println();
shape = new Triangle();
shape.draw(); // Calls Triangle's draw
shape.erase(); // Calls Triangle's erase
System.out.println();
shape = new Square();
shape.draw(); // Calls Square's draw
shape.erase(); // Calls Square's erase
}
}

Program 5


abstract class Shape
{
abstract double calculateArea();
abstract double calculatePerimeter();
}
class Circle extends Shape
{
private double radius;
public Circle(double radius)
{ this.radius = radius; }
@Override
double calculateArea()
{ return Math.PI * radius * radius; }
@Override
double calculatePerimeter()
{ return 2 * Math.PI * radius; }
}
class Triangle extends Shape
{
private double sideA, sideB, sideC;
public Triangle(double sideA, double sideB, double sideC)
{this.sideA=sideA; this.sideB=sideB; this.sideC=sideC; }
@Override
double calculateArea()
{ //Heron’s Formula - Since all 3 sides are knwon
double s = (sideA + sideB + sideC) / 2;
return Math.sqrt(s*(s-sideA)*(s-sideB)*(s-sideC));
}
@Override
double calculatePerimeter()
{ return sideA + sideB + sideC; }
}
class Main
{
public static void main(String[] args) {
Shape circle = new Circle(5);
System.out.println("Circle:");
System.out.printf("Area:%.2f\n",circle.calculateArea());
System.out.printf("Perimeter: %.2f\n",
circle.calculatePerimeter());
System.out.println();
Shape triangle = new Triangle(3, 4, 5);
System.out.println("Triangle:");
System.out.printf("Area: %.2f\n",
triangle.calculateArea());
System.out.printf("Perimeter:%.2f\n",
triangle.calculatePerimeter());
}
}
