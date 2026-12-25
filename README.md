# Merge-Two-2D-Arrays-by-Summing-values
class Solution:
    def mergeArrays(self, nums1: List[List[int]], nums2: List[List[int]]) -> List[List[int]]:
        d={}
        n=len(nums1)
        m=len(nums2)
        for i in range(n):
            x,y=nums1[i]
            d[x]=y
        for i in range(m):
            a,b=nums2[i]
            if a in d:
                d[a]+=b
            else:
                d[a]=b
        r=[]
        for i in d:
            r.append([i,d[i]])
        return sorted(r)
