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