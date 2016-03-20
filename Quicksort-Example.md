Here is an example source and output for Quicksort.

### sort.jl
    def qsort(a) quicksort(a, 0, |a|-1)

    def quicksort(a, lo, hi)
    	if lo < hi {
    		p = partition(a, lo, hi)
    		quicksort(a, lo, p-1)
    		quicksort(a, p+1, hi)
    	}
    
    def partition(a, lo, hi) {
    	{p, i} = (a[hi], lo)     ; set p and i
    	for j=lo, j < hi, j=j+1
    		if a[j] <= p {
    			a[i] <-> a[j]    ; swap a[i] and a[j]
    			i = i+1
    		}
    		
    	a[i] <-> a[hi]
    	i                        ; return i
    }
    
    

### ex_sort.jl
    import 'lib_src/sort.jl'
    
    def main {
        nums = [9,7,6,5,4,10,3,8,2,1]
        println(nums)
        qsort(nums)
        println(nums)
    }


### Output
    [9,7,6,5,4,10,3,8,2,1]
    [1,2,3,4,5,6,7,8,9,10]
    Exit status: 1
