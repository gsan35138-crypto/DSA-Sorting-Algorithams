**LINEAR SEARCH:**



import java.util.\*;

public class Main

{

&#x20;   //LINEAR SEARCH

&#x09;public static void main(String\[] args) {

&#x09;	Scanner sc=new Scanner(System.in);

&#x09;	int n=sc.nextInt();

&#x09;	int\[] arr=new int\[n];

&#x09;	for(int i=0;i<=n-1;i++)

&#x09;	{

&#x09;	    arr\[i]=sc.nextInt();

&#x09;	}

&#x09;	int searchElement=sc.nextInt();

&#x09;	for(int i=0;i<=n-1;i++)

&#x09;	{

&#x09;	    if(arr\[i]==searchElement)

&#x09;	    {

&#x09;	        System.out.println(searchElement + " is found at index "+i);

&#x09;	        return;

&#x09;	    }

&#x09;	}

&#x09;	System.out.println("NOT FOUND");

&#x09;}

}







BINARY SEARCH(ITERATIVE APPROACH):



import java.util.\*;

public class Main

{

&#x20;   //BINARY SEARCH---->Only for Sorted Array.(ITERATIVE APPROACH)

&#x09;public static void main(String\[] args) {

&#x09;	Scanner sc=new Scanner(System.in);

&#x09;	int n=sc.nextInt();

&#x09;	int\[] arr=new int\[n];

&#x09;	for(int i=0;i<=n-1;i++)

&#x09;	{

&#x09;	    arr\[i]=sc.nextInt();

&#x09;	}

&#x09;	int searchElement=sc.nextInt();

&#x09;	int start=0;

&#x09;	int end=n-1;

&#x09;	while(start<=end)

&#x09;	{

&#x09;	    int middleIndex=(start+end)/2;

&#x09;	    if(arr\[middleIndex]==searchElement)

&#x09;	    {

&#x09;	        System.out.println(searchElement + " is found at index "+middleIndex);

&#x09;	        return;

&#x09;	    }

&#x09;	    else if(arr\[middleIndex]>searchElement) end=middleIndex-1;

&#x09;	    else start=middleIndex+1;

&#x09;	}

&#x09;	System.out.println("NOT FOUND");

&#x09;}

}





BINARY SEARCH(RECURSIVE APPROACH):



import java.util.\*;

public class Main

{

&#x20;   static int binarySearch(int\[] arr,int searchElement,int start,int end)

&#x20;   {

&#x20;       if(start>end) return -1;

&#x20;       int middleIndex=(start+end)/2;

&#x09;    if(arr\[middleIndex]==searchElement) return middleIndex;

&#x09;    else if(arr\[middleIndex]>searchElement) return binarySearch(arr,searchElement,start,middleIndex-1);

&#x09;    else return binarySearch(arr,searchElement,middleIndex+1,end);

&#x20;   }

&#x20;   //BINARY SEARCH---->Only for Sorted Array.(RECURSIVE APPROACH)

&#x09;public static void main(String\[] args) {

&#x09;	Scanner sc=new Scanner(System.in);

&#x09;	int n=sc.nextInt();

&#x09;	int\[] arr=new int\[n];

&#x09;	for(int i=0;i<=n-1;i++)

&#x09;	{

&#x09;	    arr\[i]=sc.nextInt();

&#x09;	}

&#x09;	int searchElement=sc.nextInt();

&#x09;	System.out.println(binarySearch(arr,searchElement,0,n-1));

&#x09;}

}







SELECTION SORT:



import java.util.\*;

public class Main

{

&#x09;public static void main(String\[] args) {

&#x20;       Scanner sc=new Scanner(System.in);

&#x20;       int n=sc.nextInt();

&#x20;       int\[] arr=new int\[n];

&#x20;       for(int i=0;i<n;i++)

&#x20;       {

&#x20;           arr\[i]=sc.nextInt();

&#x20;       }

&#x20;       for(int i=0;i<=n-2;i++)

&#x20;       {

&#x20;           int min=arr\[i];

&#x20;           int minIndex=i;

&#x20;           for(int j=i;j<=n-1;j++)

&#x20;           {

&#x20;               if(arr\[j]<min)

&#x20;               {

&#x20;                   min=arr\[j];

&#x20;                   minIndex=j;

&#x20;               }

&#x20;           }

&#x20;           if(i!=minIndex){

&#x20;               int temp=arr\[i];

&#x20;               arr\[i]=arr\[minIndex];

&#x20;               arr\[minIndex]=temp;

&#x20;           }

&#x20;       }

&#x20;       System.out.println(Arrays.toString(arr));

&#x09;}

}







BUBBLE SORT:



import java.util.\*;

public class Main

{

&#x09;public static void main(String\[] args) {

&#x20;       Scanner sc=new Scanner(System.in);

&#x20;       int n=sc.nextInt();

&#x20;       int\[] arr=new int\[n];

&#x20;       for(int i=0;i<n;i++)

&#x20;       {

&#x20;           arr\[i]=sc.nextInt();

&#x20;       }

&#x20;       for(int i=0;i<=n-2;i++)

&#x20;       {

&#x20;           int swap=0;

&#x20;           for(int j=0;j<=n-2-i;j++)

&#x20;           {

&#x20;               if(arr\[j]>arr\[j+1])

&#x20;               {

&#x20;                   int temp=arr\[j];

&#x20;                   arr\[j]=arr\[j+1];

&#x20;                   arr\[j+1]=temp;

&#x20;                   swap=1;

&#x20;               }

&#x20;           }

&#x20;           System.out.println(Arrays.toString(arr));

&#x20;           if(swap==0) break;

&#x20;       }

&#x20;       System.out.println(Arrays.toString(arr));

&#x09;}

}





MERGE SORT:



import java.util.\*;

public class Main

{

&#x20;   static void mergesort(int\[] arr)

&#x20;   {

&#x20;       //Base case

&#x20;       if(arr.length==1) return;

&#x20;       int mid=(0+(arr.length-1))/2;

&#x20;       int\[] left=Arrays.copyOfRange(arr,0,mid+1);

&#x20;       int\[] right=Arrays.copyOfRange(arr,mid+1,arr.length);   

&#x20;       mergesort(left);

&#x20;       mergesort(right);

&#x20;       int i=0;

&#x20;       int j=0;

&#x20;       int k=0;

&#x20;       while(i<=left.length-1 \&\& j<=right.length-1)

&#x20;       {

&#x20;           if(left\[i]<right\[j])

&#x20;           {

&#x20;               arr\[k]=left\[i];

&#x20;               i++;

&#x20;           }

&#x20;           else{

&#x20;               arr\[k]=right\[j];

&#x20;               j++;

&#x20;           }

&#x20;           k++;

&#x20;       }

&#x20;       //Remaining Left Array Element

&#x20;       while(i<=left.length-1)

&#x20;       {

&#x20;           arr\[k]=left\[i];

&#x20;           k++;

&#x20;           i++;

&#x20;       }

&#x20;       //Remaining Right Array Element

&#x20;       while(j<=right.length-1)

&#x20;       {

&#x20;           arr\[k]=right\[j];

&#x20;           k++;

&#x20;           j++;

&#x20;       }

&#x20;   }

&#x09;public static void main(String\[] args) {

&#x09;	Scanner sc=new Scanner(System.in);

&#x20;       int n=sc.nextInt();

&#x20;       int\[] arr=new int\[n];

&#x20;       for(int i=0;i<n;i++)

&#x20;       {

&#x20;           arr\[i]=sc.nextInt();

&#x20;       }

&#x20;       mergesort(arr);

&#x20;       System.out.println(Arrays.toString(arr));

&#x09;}

}





QUICK SORT:



import java.util.\*;

public class Main

{

&#x20;   static void quicksort(int\[] arr,int low,int high)

&#x20;   {

&#x20;       if(low<high){

&#x20;           int pivotIndex=partition(arr,low,high);

&#x20;           quicksort(arr,low,pivotIndex-1);

&#x20;           quicksort(arr,pivotIndex+1,high);

&#x20;       }

&#x20;   }

&#x20;   static int partition(int\[] arr,int low,int high)

&#x20;   {

&#x20;       int i=low-1;

&#x20;       int pivot=arr\[high];

&#x20;       for(int j=low;j<high;j++)

&#x20;       {

&#x20;           if(arr\[j]<pivot)

&#x20;           {

&#x20;               //increment i;

&#x20;               i++;

&#x20;               //swap ith index and jth index value

&#x20;               if(i!=j)

&#x20;               {

&#x20;                   int temp=arr\[i];

&#x20;                   arr\[i]=arr\[j];

&#x20;                   arr\[j]=temp;

&#x20;               }

&#x20;           }

&#x20;       }

&#x20;       //swap (i+1) index and pivot(high).

&#x20;       if(high!=(i+1))

&#x20;       {

&#x20;           int temp=arr\[i+1];

&#x20;           arr\[i+1]=arr\[high];

&#x20;           arr\[high]=temp;

&#x20;       }

&#x20;       return i+1;

&#x20;   }

&#x09;public static void main(String\[] args) {

&#x09;	Scanner sc=new Scanner(System.in);

&#x20;       int n=sc.nextInt();

&#x20;       int\[] arr=new int\[n];

&#x20;       for(int i=0;i<n;i++)

&#x20;       {

&#x20;           arr\[i]=sc.nextInt();

&#x20;       }

&#x20;       quicksort(arr,0,arr.length-1);

&#x20;       System.out.println(Arrays.toString(arr));

&#x09;}

}



INSERATION SORT 



import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       int n = sc.nextInt();

&#x20;       int\[] arr = new int\[n];

&#x20;       for (int i = 0; i <= n - 1; i++) {

&#x20;           arr\[i] = sc.nextInt();

&#x20;       }

&#x20;       for (int i = 1; i < n; i++) {

&#x20;           int key = arr\[i];

&#x20;           int j = i - 1;

&#x20;           while (j >= 0 \&\& arr\[j] > key) {

&#x20;               arr\[j + 1] = arr\[j];

&#x20;               j--;

&#x20;           }

&#x20;           arr\[j + 1] = key;

&#x20;       }

&#x20;       System.out.println(Arrays.toString(arr));

&#x20;   }

}



