## 2 Getting Started
### 2.1 Insertion sort
#### 2.1.1
![screenshot of sample](http://ipic.su/img/img7/fs/Screenshot_3.1501140552.png)

    var a = [31, 41, 59, 26, 41, 58];

    for (var i = 2; i <= a.length; i++) {
	    var key = a[i],
		    j = i - 1;
	    while (j >= 0 && a[j] > key) {
		    a[j+1] = a[j];
		    j = j - 1;
		    a[j+1] = key;
	    }
    }
    console.log(a);
    
    //[26, 31, 41, 41, 58, 59]

#### 2.1.2
    var a = [31, 41, 59, 26, 41, 58];

    for (var i = 0; i <= a.length; i++) {
	    var key = a[i],
		    j = i - 1;
	    while (j >= 0 && a[j] < key) {
		    a[j+1] = a[j];
		    j = j - 1;
		    a[j+1] = key;
	    }
    }
    console.log(a);

    //[59, 58, 41, 41, 31, 26]

#### 2.1.3
The searching problem:

     function doSearch(arr, v) {
         for (var i = 0; i < arr.length; i++) {
             if (arr[i] === v) {
        	     console.log(i);
                 return true;
             }
         }
         console.log("NIL");
         return false;
     }

     doSearch([1, 5, 4, 8], 4);

     //2

#### 2.1.4
![screenshot of sample](http://ipic.su/img/img7/fs/Screenshot_1.1501503131.png)

    function start(arrA, arrB) {
         var arrC = [];
         var n = arrA.length = arrB.length;
         arrC.length = n+1;
         var carry = 0;
    for (var i = 1; i <= n; i++) {
        arrC[i+1] = (arrA[i] + arrB[i] + carry) % 2;
        carry = (arrA[i] + arrB[i] + carry) / 2; 
        arrC[i+1] = carry;
        console.log(arrC);
        }
    }
    start([1,0,0,1], [0,0,1,1]);

    //[undefined × 2, 0, 0.5, 1.25, NaN]
    // underfined = 0, NaN = 1
    //>>>>[0, 0, 0, 1, 1]

***
### 2.2 Analyzing algorithms
#### 2.2.1
Θ(n^3)

#### 2.2.2
Selection sort

    function SelectionSort(A) {    
	var n = A.length;
	for (var i = 0; i < n-1; i++) { 
    	var min = i;
    	for (var j = i+1; j < n; j++) { 
    		if (A[j] < A[min]) {
    			min = j; 
    		} 
    	}
    	var t = A[min]; 
    	A[min] = A[ i ]; 
    	A[ i ] = t;
     }
	console.log(A);    
     }

     SelectionSort([5,6,8,4,3,2]);

#### 2.2.3

* The average situation should be to find (n + 1) / 2 elements 
* worst case is n
* Assuming equal probability of occurrence 1/n, average number of elements which need to be checked is 1/n * (1 + 2 + ... +n) = (n+1)/2. Running time is Θ(n)
* Worst case, the element to search is dead last in the array. In that case n elements need to be searched. Running time is Θ(n)
//So are Θ (n)

#### 2.2.4

Modify the algorithm so it checks whether the input satisfies some special case condition. If it does, output a pre-computed answer.

***
### 2.3  Designing algorithms
#### 2.3.1

Merge Sort

![screenshot of sample](http://ipic.su/img/img7/fs/merge.1501587784.png)

#### 2.3.2

    var a = [34, 203, 3, 746, 200, 984, 198, 764, 9];
 
    function mergeSort(arr)
    {
        if (arr.length < 2)
            return arr;
 
        var middle = parseInt(arr.length / 2);
        var left   = arr.slice(0, middle);
        var right  = arr.slice(middle, arr.length);
 
        return merge(mergeSort(left), mergeSort(right));
    }
 
    function merge(left, right)
    {
        var result = [];
 
        while (left.length && right.length) {
            if (left[0] <= right[0]) {
                result.push(left.shift());
            } else {
                result.push(right.shift());
            }
        }
 
        while (left.length)
            result.push(left.shift());
 
        while (right.length)
            result.push(right.shift());
 
        return result;
    }
 
    console.log(mergeSort(a));