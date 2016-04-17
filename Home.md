
package arraysort;


public class ArraySort {
    
      public  int[] arr={5, 10, 4, 7, 45};
     
    public void Sort(int n)
    {
        int temp;
        for(int i=0; i<(n-1); i++)
        {
            for(int j=0; j<(n-1); j++ )
            {
                if(arr[j] > arr[j+1])
                {
                    temp=arr[j];
                    arr[j]=arr[j+1];
                    arr[j+1]=temp;
                }
            }
        }
        System.out.println("sorted array");
        for(int j=0; j<n; j++)
        {
            System.out.println(arr[j]);
        }
    }

    
    public static void main(String[] args) {
         int n=5; 
        ArraySort obj = new ArraySort();
       
        obj.Sort(n);
            
        
    }
    
}
#Stack in Array
package stack;


public class Stack {

        public int[] stack=new int[10];

        int top;

      Stack()

      {

          this.top = -1;

      }

      public boolean isFull()

      {

          if(top == 10-1)

            //stack is full

           return true;

          else

              return false;

      }

    public boolean isEmpty()

    {

        if(top == -1)

            //stack is empty

          return true;

        else

            return false;

    }

    public void push(int n)

    {

        if(isFull()== true)

            System.out.print("stack is full");

        else

        {

            top = top+1;

            stack[top] = n;

        }

    }

    public void pop()

    {

        if(isEmpty() == true)

            System.out.print("stack is empty");

        else

        { 

            top = top-1;

        }

    }

    void display()

    {

        if(isEmpty() == true)

            System.out.print("stack is empty");

        else

        {

            System.out.println("stack elements");

            for(int i=top; i>=0; i--)

            {

                System.out.println(stack[i] +" ");

            }

        } 
  
    }

    public static void main(String[] args) {

        Stack obj = new Stack();

        obj.push(10);

        obj.push(20);

        obj.push(30);

        obj.pop();

        obj.display();

       
    }

    
}

