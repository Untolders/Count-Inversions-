Given an array of integers arr[]. You have to find the Inversion Count of the array. 
Note : Inversion count is the number of pairs of elements (i, j) such that i < j and arr[i] > arr[j].

Examples:
```
Input: arr[] = [2, 4, 1, 3, 5]
Output: 3
Explanation: The sequence 2, 4, 1, 3, 5 has three inversions (2, 1), (4, 1), (4, 3).
```
```
Input: arr[] = [2, 3, 4, 5, 6]
Output: 0
Explanation: As the sequence is already sorted so there is no inversion count.
```
```
Input: arr[] = [10, 10, 10]
Output: 0
Explanation: As all the elements of array are same, so there is no inversion count.
```
Constraints:
1 ≤ arr.size() ≤ 105
1 ≤ arr[i] ≤ 104

```cpp
class Solution {
  public:
  int Merge(vector<int> &arr, int l, int m, int r)
    {
        vector<int> merged(r-l+1);
        int i = l, j = m+1, k = 0, cnt = 0;
        while(i<m+1 and j<r+1){
            if(arr[i]>arr[j]){
                merged[k] = arr[j];
                cnt+=(m-i+1);
                j++;
            }
            else{
                merged[k] = arr[i];
                i++;
            }
            k++;
        }
        while(i<m+1){
            merged[k] = arr[i];
            i++;
            k++;
        }
        while(j<r+1){
            merged[k] = arr[j];
            j++;
            k++;
        }
        
        for(int i = 0;i<(r-l+1);i++)
        {
            arr[l+i] = merged[i];
        }
        return cnt;
    }
    int MergeSort(vector<int> &arr, int l, int r){
        if(l>=r)return 0;
        int m = l + (r-l)/2;
        int lc = MergeSort(arr, l, m);
        int rc = MergeSort(arr, m+1, r);
        
        int mc = Merge(arr, l, m, r);
        
        return lc+rc+mc;
    }
    int inversionCount(vector<int> &arr) {
        return MergeSort(arr, 0, arr.size()-1);
    }
};

```
