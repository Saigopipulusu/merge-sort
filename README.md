# merge-sort
Merge sort Technique
def mergesort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = mergesort(arr[:mid])
    right = mergesort(arr[mid:])
    
    return merge(left, right)

def merge(left, right):
    i = j = 0
    finalarr = []
    
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            finalarr.append(left[i])
            i += 1
        else:
            finalarr.append(right[j])
            j += 1
    
    finalarr.extend(left[i:])
    finalarr.extend(right[j:])
    return finalarr

arr=[3,5,2,1,4]
result=mergesort(arr)
print(result)
        
