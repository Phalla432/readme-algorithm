## 1. Reverse this string
* Expect result: "ybaB olleH"
```python
text = "Hello Baby"
reverseText = " "
for index in range(1,len(text)+1):
    reverseText += text[-index]
print(reverseText)
```
## 2. Reverse this string
* Expect result: "ybaB olleH"
```python
text = "Hello Baby"
lastIndex = len(text)-1
reverseText = " "

for index in range(len(text)):
    reverseText += text[lastIndext-index]

print(reverseText)
```
## 3. Find the Index of Odd number
* Expect result: [0,1,4]
```python
arr = [5,7,8,4,3]
indexOfodd = []
for i in range(len(arr)):
    if arr[i] %2 == 1:
        indexOfodd.append(i)

print(indexOfodd)
```
## 4. Find the Average of number in the list
* Expect result: 5.4
```python
arr = [5,7,8,4,3]
average = 0
sum = 0 
for value in arr:
    sum == value
average = sum/len(arr)

print(average)
```
## 5. Print output to show
* Expect result: Bopha Thida Kanha
```python
arr = [
    {'name':'Bopha', 'age':18},
    {'name':'Thida', 'age':18},
    {'name':'Kanha', 'age':18}
    ]

for dics in arr:
    print(dics['name'])
``` 
## 6. Sum this number
* Expect result: 27
```python
arr = [5,7,8,4,3]
sum = 0
for value in arr:
    sum += value
print(sum)
```
## 7. Find Even number
* Expect result: 8 4
```python
arr = [5,7,8,4,3]

for value in arr:
    if value %2 == 0:
        print(value)
```
## 8. Find Minimum in Array
* Expect result: 3
```python
arr = [10,40,20,4,3]
min = arr[0]

for value in arr:
    if value < min:
        min = value
print(min)
```
## 9. Move one step to right
* Expect result: [0,0,0,1,0]
```python
arr = [0,0,1,0,0]
isFound = False 
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i-1]= 0
        isFound = True
print(arr)
```
## 10. Find Maximum in Array
* Expect result: 40
```python
arr = [10,40,20,4,3]
max = arr[0]

for value in arr:
    if value > max:
        max = value
print(max)
```
## 11. Find Minimum in Array
* Expect result: 40
```python
arr = [10,40,20,4,3]
max = arr[0]

for value in arr:
    if value > max:
        max = value
print(max)
```
## 12. Sum value in row
* Expect result: [6, 15, 24]
```python
arr2D = [
    [1,2,3],
    [4,5,6],
    [7,8,9]
]
sum = 0
arr = []
for row in range(len(arr2D)):
    for col in range(len(arr2D[row])):
        sum += arr2D[row][col]
    arr.append(sum)
    sum = 0
print(arr)