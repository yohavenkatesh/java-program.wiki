      JAVA WORKSHEET 2
1. program to calculate the volume

package box1;
public class box1 {
static class box
{
double h;
double w;
double d;
double vol;
}
public static void main(String[] args) 
{
//TO CREATE CLASS OBJECT
box obj1 = new box();
//INITIALIZE VALUES
obj1.d=10;
obj1.w=30;
obj1.h=20;
//CALCULATING VOLUME
double vol=(obj1.d*obj1.w*obj1.h);
System.out.println("volume="+vol);
}
}

output:
volume= 6000

2. program to calculate the volume by using method

package volume2;
class box
{
double h;
double w;
double d;
double vol;
}
public class Volume2 {
public static void main(String[] args)
{
// TODO code application logic here
box obj=new box();
obj.h=10;
obj.w=20;
obj.d=30;
box obj1=new box();
obj1.vol=calvol(obj.h,obj.w,obj.d,obj1.vol);
System.out.println(“volume=”+obj1.vol);
}
static double calvol(double h,double w, double d,double vol)
{
vol= h*w*d;
return vol;
}
}

output:
volume= 6000

3.program to perform function of calculator using methods

package arithematic;

/**
 *
 * @author ADMIN
 */
import java.util.Scanner;
class arthematic
{
    int s;
    public int add(int e,int d)
    {
        s=e+d;
        return s;
    }
    public int sub(int e,int d)
    {
        s=e-d;
        return s;
    }
    public int mul(int e,int d)
    {
        s=e*d;
        return s;
    }
    public int div(int e,int d)
    {
        s=e/d;
        return s;
    }
}
public class Arithematic {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       // TODO code application logic here
        arthematic obj1 =new arthematic();
        int a,b;
        Scanner obj = new Scanner(System.in);
        a=obj.nextInt();
        b=obj.nextInt();
        int c=obj1.add(a,b);
        System.out.println("add="+c);
        int d=obj1.sub(a,b);
        System.out.println("sub="+d);
        int e=obj1.mul(a,d);
        System.out.println("mul="+e);
        int f=obj1.div(a,b);
        System.out.println("div="+f);
        
    }
    
}

output:

10
5
add=15
sub=5
mul=50
div=2

4.program to get information of students from user and display it by using class.


 package array.of.obj;

/**
 *
 * @author ADMIN
 */
//import java.util.scanner;
import java.util.Scanner;
class student
{
    String name;
    String dept;
    int m1,m2,m3,avg;
    public void getdata()
    {
        Scanner obj=new Scanner(System.in);
        //string[] name=new string
        name=obj.next();
        dept=obj.next();
        m1=obj.nextInt();
        m2=obj.nextInt();
        m3=obj.nextInt();
     }
    public void markscal()
    {
        avg=(m1+m2+m3)/3;
        System.out.println("average="+avg);
        System.out.println("status calculation:");
        if((m1>40)&&(m2>40)&&(m3>40))
        {
            System.out.println("he is pass!");
        }
        else
            System.out.println("he is fail!");
        System.out.println("Grade calculation!");
        
        if(avg>90&&avg<=100)
            System.out.println("o grade");
        if(avg>70&&avg<=90)
            System.out.println("A grade");
        if(avg>50&&avg<=70)
            System.out.println("B grade");
        if(avg>=40&&avg<=50)
            System.out.println("C grade");
        else if(avg<40)
            System.out.println("RE APPEAR!");
        
    }
    public void display()
    {
      System.out.println("name="+name);
      System.out.println("dept="+dept);
      System.out.println("mark 1="+m1);
      System.out.println("mark 2="+m2);
      System.out.println("mark 3="+m3);
    }
}
     
         
     
    
public class ArrayOfObj {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args)
    {
        // TODO code application logic here
       student obj1=new student();
       for(int i=0;i<2;i++)
       {
           obj1.getdata();
           obj1.markscal();
           System.out.println("student detail:"+(i+1));
           obj1.display();
       }
       
    }
} 

output:
yoha
cse
80
80
80
average=80
status calculation:
he is pass!
Grade calculation!
A grade
student detail:1
name=yoha
dept=cse
mark 1=80
mark 2=80
mark 3=80
venkatesh
ece
90
90
90
average=90
status calculation:
he is pass!
Grade calculation!
A grade
student detail:2
name=venkatesh
dept=ece
mark 1=90
mark 2=90
mark 3=90
