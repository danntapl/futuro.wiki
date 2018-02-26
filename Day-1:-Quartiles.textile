def quartil (arr):
  n=len(arr)
  if n % 2 == 0:
    i=int(n/2)
    answer=int((arr[i-1]+arr[i])/2)
  else:
    answer=arr[int(n/2)]
  return(answer)
arr=[]
larr=[]
harr=[]
n=int(input())
valores=input().strip().split()
for i, value in enumerate(valores):
  arr.append(int(value)) 
mid=int(n//2)
arr.sort()
larr=arr[:mid]
if n%2 != 0:
  mid=mid+1
harr=arr[mid:]
q1=quartil(larr)
q2=quartil(arr)
q3=quartil(harr)
print(q1)
print(q2)
print(q3)
