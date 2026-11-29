## INDEX
[Program 1- WAP to print numbers from 1 to 10.](#Program-1)

[Program 2- WAP to check whether a number is positive negative or zero.](#Program-2)

[Program 3- WAP to import the math module and find square root, power, factorial of a number.](#Program-3)

[Program 4- Write a program to show linear search in python.](#Program-4)

[Program 5- Write a program to show binary search in python.](#Program-5)

[Program 6- WAP to sort an array using Insertion Sort Algorithm.](#Program-6)

[Program 7- WAP to sort an array using Selection Sort Algorithm.](#Program-7)

[Program 8- WAP to sort an array using Merge Sort Algorithm.](#Program-8)

[Program 9- WAP to sort an array using Quick Sort Algorithm.](#Program-9)

[Program 10- Write a Python program to plot a line graph using the given x and y values.](Program-10)

[Program 11- Write a Python program to plot multiple graphs for log(n), n, n log(n), and n².](Program-11)

[Program-12 Write a Python program to demonstrate different functions of the math module.](Program-12)

[Program-13 Write a Python program to demonstrate constant time complexity.](Program-13)

[Program-14 Write a Python program to demonstrate logarithmic time complexity.](Program-14)

[Program-15 Write a Python program to demonstrate square root time complexity.](Program-15)

[Program-16 WAP to sort an array using counting sort.](#Program-16)

[Program-17 Write a python program to design an unweighted graph.](#Program-17)

[Program-18 Write a python program to demonstrate weighted, undirected graph.](#Program-18)

[Program-19 Write a python program to demonstrate directed, weighted graph.](#Program-19)

[Program-20 Write a python program to implement Fibonacci series using Dynamic Programming.](#Program-20)

[Program-21 Write a python program to implement 0/1 knapsack Problen using Greedy Approach.](#Program-21)

[Program-22 Write a python program to implement the Fractional Knapsack problem using the Greedy Approach.](#Program-22)

[Program-23 Write a Python program to plot multiple graphs using Matplotlib.](#Program-23)

[Program-24 Write a Python program to find the memory usage of a program using the tracemalloc module.](#Program-24)

[Program-25 Write a Python program to implement a C-like array with insertion and deletion operations.](#Program-25)

[Program-26 Write a Python program to demonstrate Class Methods and Static Methods.](#Program-26)

[Program-27 Write a Python program to demonstrate the difference between Class Method and Static Method.](#Program-27)

[Program-28 Write a Python program to implement Dijkstra's Algorithm to find the shortest path in a weighted graph.](#Program-28)

[Program-29  Write a Python program to implement Bellman-Ford Algorithm to find the shortest path in a weighted graph.](#Program-29)

[Program-30 Write a Python program to implement Prim's Algorithm to find the Minimum Spanning Tree (MST) of a weighted undirected graph.](#Program-30)

[Program-31 Write a Python program to implement Kruskal's Algorithm to find the Minimum Spanning Tree (MST) of a weighted undirected graph.](#Program-31)

## Program-1
```
for i in range(1, 11):
    print(i)

```
<img width="415" height="325" alt="image" src="https://github.com/user-attachments/assets/95fcc995-7e9a-4d6c-af7f-27a92bdd95ed" />

## Program-2
```
num = int(input("Enter a number: "))

if num > 0:
    print("Positive number")
elif num < 0:
    print("Negative number")
else:
    print("Zero")

```
<img width="443" height="217" alt="image" src="https://github.com/user-attachments/assets/af9caab1-47f5-4446-a154-e04d68ca1fef" />

## Program-3
```
import math

num = int(input("Enter a number: "))

# Finding square root
print("Square root:", math.sqrt(num))

# Finding power (num raised to 2)
print("Power:", math.pow(num, 2))

# Finding factorial
print("Factorial:", math.factorial(num))
```
<img width="570" height="242" alt="image" src="https://github.com/user-attachments/assets/8d8390a3-96db-45a6-86ed-6543858435a2" />


## Program-4
```
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1


numbers = [10, 20, 30, 40, 50]
target = 30

result = linear_search(numbers, target)

if result != -1:
    print("Element found at index", result)
else:
    print("Element not found")
```
<img width="452" height="133" alt="image" src="https://github.com/user-attachments/assets/8345146e-d222-478d-8d57-42a3a07258c4" />

## Program-5
```
def binary_search(arr,key):
    low=0
    high=len(arr)-1
    while low<=high:
        mid=(low+high)//2
        
        if arr[mid]==key:
            return mid
        elif arr[mid]<key:
            low=mid+1
        else:
            high=mid-1
    return -1
arr=[10,20,30,40,50]
key=int(input("Enter element to search"))
result=binary_search(arr,key)
if result!=-1:
    print("Element found at index",result)
else:
    print("Element not found")
```
<img width="607" height="168" alt="image" src="https://github.com/user-attachments/assets/e9748128-006c-4021-a1d8-b429d8a5292a" />

## Program-6
```
arr = [5, 2, 4, 1, 3]

n = len(arr)

for i in range(1, n):
    key = arr[i]
    j = i - 1

    while j >= 0 and arr[j] > key:
        arr[j + 1] = arr[j]
        j = j - 1

    arr[j + 1] = key

print("Sorted Array:", arr)

```
<img width="468" height="185" alt="image" src="https://github.com/user-attachments/assets/0583df04-9aa2-4d8f-98d4-0e10f085220a" />

## Program-7
```
arr = [64, 25, 12, 22, 11]

n = len(arr)

for i in range(n):
    min_index = i

    for j in range(i + 1, n):
        if arr[j] < arr[min_index]:
            min_index = j

    arr[i], arr[min_index] = arr[min_index], arr[i]

print("Sorted Array:", arr)

```
<img width="495" height="245" alt="image" src="https://github.com/user-attachments/assets/61cc3193-7014-4821-b820-3909de33d651" />

## Program-8
```
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2

        left = arr[:mid]
        right = arr[mid:]

        merge_sort(left)
        merge_sort(right)

        i = j = k = 0

        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                arr[k] = left[i]
                i += 1
            else:
                arr[k] = right[j]
                j += 1
            k += 1

        while i < len(left):
            arr[k] = left[i]
            i += 1
            k += 1

        while j < len(right):
            arr[k] = right[j]
            j += 1
            k += 1


arr = [38, 27, 43, 3, 9, 82, 10]

merge_sort(arr)

print("Sorted Array:", arr)

```
<img width="563" height="193" alt="image" src="https://github.com/user-attachments/assets/5137a3dd-a787-40ff-b4a5-d942f2e9a39c" />

## Program-9
```
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[-1]

    left = [x for x in arr[:-1] if x <= pivot]
    right = [x for x in arr[:-1] if x > pivot]

    return quick_sort(left) + [pivot] + quick_sort(right)


arr = [10, 7, 8, 9, 1, 5]

sorted_arr = quick_sort(arr)

print("Sorted Array:", sorted_arr)

```
## Program-10
```
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Graph")
plt.show()
```
<img width="801" height="601" alt="image" src="https://github.com/user-attachments/assets/b9682426-1f07-4d31-addc-70744d2f0ee3" />

## Program-11
```
import matplotlib.pyplot as plt
import math

x = [1, 2, 3, 4, 5]

y1 = [math.log(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log(i) for i in x]
y4 = [i * i for i in x]

plt.plot(x, y1, marker='o')
plt.plot(x, y2, marker='o')
plt.plot(x, y3, marker='o')
plt.plot(x, y4, marker='o')

plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.grid(True)
plt.show()
```
<img width="796" height="607" alt="image" src="https://github.com/user-attachments/assets/1c9d77c0-637f-4825-b582-1e959835cb53" />

## Program-12
```
import math

print(math.sqrt(25))
print(math.pow(2, 3))
print(math.ceil(4.2))
print(math.floor(4.8))
print(math.factorial(5))
print(math.log(10))
print(math.log10(100))
print(math.sin(math.pi/2))
print(math.cos(0))
print(math.tan(0))
print(math.radians(180))
print(math.degrees(math.pi))
print(math.gcd(12, 18))
print(math.fabs(-7))
```
<img width="447" height="293" alt="image" src="https://github.com/user-attachments/assets/be245a0d-6020-4d8c-94f2-0bb7ac2ab931" />

## Program-13
```
arr = [10, 20, 30]

print(arr[0])
```
<img width="442" height="120" alt="image" src="https://github.com/user-attachments/assets/9c19cdef-2f14-47ee-a9ce-6823155c85aa" />

## Program -14
```
n = int(input("Enter n: "))

while n > 1:
    n = n // 2
```
<img width="381" height="120" alt="image" src="https://github.com/user-attachments/assets/37223fcd-55f6-404a-ab35-872b7957ce12" />

## Program-15
```
n = int(input("Enter n: "))

i = 1

while i * i <= n:
    i += 1
```
<img width="286" height="201" alt="image" src="https://github.com/user-attachments/assets/ddeae4f4-4502-459b-bf4c-82caad78f227" />

## Program-16
```
arr = [4, 2, 2, 8, 3, 3, 1]

max_val = max(arr)

count = [0] * (max_val + 1)

# Count the frequency of each element
for num in arr:
    count[num] += 1

# Create the sorted array
sorted_arr = []

for i in range(len(count)):
    for j in range(count[i]):
        sorted_arr.append(i)

print("Sorted Array:", sorted_arr)
```
<img width="542" height="237" alt="image" src="https://github.com/user-attachments/assets/67fd558a-54b1-4bce-9ca6-b684699bc962" />

## Program-17
```
# Creating an unweighted graph using adjacency list

graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'D'],
    'D': ['B', 'C'],
    'E': ['B']
}

# Display the graph
print("Unweighted Graph:")

for node in graph:
    print(node, "->", graph[node])
```
<img width="330" height="296" alt="image" src="https://github.com/user-attachments/assets/f580284f-a602-4c38-bf7a-94cf1c182733" />

## Program-18
```
# Creating a weighted undirected graph

graph = {
    'A': [('B', 5), ('C', 3)],
    'B': [('A', 5), ('D', 2)],
    'C': [('A', 3), ('D', 4)],
    'D': [('B', 2), ('C', 4)]
}

# Displaying the graph
print("Weighted Undirected Graph:")

for node in graph:
    print(node, "->", graph[node])

```
<img width="430" height="250" alt="image" src="https://github.com/user-attachments/assets/764cf660-0ca7-4835-bc59-264f9dbe82eb" />

## Program-19
```
# Creating a directed weighted graph

graph = {
    'A': [('B', 5), ('C', 3)],
    'B': [('D', 2)],
    'C': [('D', 4)],
    'D': []
}

# Displaying the graph
print("Directed Weighted Graph:")

for node in graph:
    print(node, "->", graph[node])
```
<img width="378" height="217" alt="image" src="https://github.com/user-attachments/assets/f42c79f8-40e7-4090-bbdd-1ebb74eb6b8a" />

## Program-20
```
# Fibonacci Series using Dynamic Programming

def fibonacci(n):
    dp = [0] * (n + 1)

    dp[0] = 0

    if n > 0:
        dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp


n = int(input("Enter the number of terms: "))

result = fibonacci(n)

print("Fibonacci Series:")

for i in range(n):
    print(result[i], end=" ")
```
<img width="435" height="187" alt="image" src="https://github.com/user-attachments/assets/795177ea-4bbc-4281-a81d-cd44c91c2a90" />

## Program-21
```
# 0/1 Knapsack using Greedy Approach

def knapsack(weights, values, capacity):
    n = len(weights)

    items = []

    for i in range(n):
        ratio = values[i] / weights[i]
        items.append((ratio, weights[i], values[i]))

    # Sort items by value/weight ratio
    items.sort(reverse=True)

    total_value = 0
    total_weight = 0

    for ratio, weight, value in items:
        if total_weight + weight <= capacity:
            total_weight += weight
            total_value += value

    return total_value


weights = [10, 20, 30]
values = [60, 100, 120]
capacity = 50

result = knapsack(weights, values, capacity)

print("Maximum Value:", result)
```
<img width="356" height="183" alt="image" src="https://github.com/user-attachments/assets/bcfe51b1-293c-49aa-8608-65a7a8460e23" />

## Program-22
```
# Fractional Knapsack using Greedy Approach

def fractional_knapsack(weights, values, capacity):
    n = len(weights)

    items = []

    for i in range(n):
        ratio = values[i] / weights[i]
        items.append((ratio, weights[i], values[i]))

    # Sort items by value/weight ratio
    items.sort(reverse=True)

    total_value = 0

    for ratio, weight, value in items:
        if capacity >= weight:
            capacity -= weight
            total_value += value
        else:
            total_value += ratio * capacity
            break

    return total_value


weights = [10, 20, 30]
values = [60, 100, 120]
capacity = 50

result = fractional_knapsack(weights, values, capacity)

print("Maximum Value:", result)
```
<img width="437" height="192" alt="image" src="https://github.com/user-attachments/assets/9539451b-0165-4ecb-b80b-6e6b37ea6f23" />

## Program-23
```
import matplotlib.pyplot as plt
import math

x = [1, 2, 3, 4, 5]

y1 = [math.log(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log(i) for i in x]
y4 = [i * i for i in x]

plt.plot(x, y1, marker='o')
plt.plot(x, y2, marker='o')
plt.plot(x, y3, marker='o')
plt.plot(x, y4, marker='o')

plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.grid(True)

plt.show()
```
<img width="796" height="645" alt="image" src="https://github.com/user-attachments/assets/407bb0f0-16ab-4cb0-8e1a-7b29f0cb7f1b" />

## Program-24
```
import tracemalloc

# Start tracing memory
tracemalloc.start()

# Program
a = [i for i in range(100000)]

# Get current and peak memory usage
current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

# Stop tracing memory
tracemalloc.stop()
```
<img width="535" height="223" alt="image" src="https://github.com/user-attachments/assets/a696acd6-63aa-47e1-ad64-2be1420d23f4" />

## Program-25
```
# C-Like Array in Python

MAX = 10
arr = [0] * MAX

n = 5

arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50

for i in range(n):
    print(arr[i])
```
<img width="357" height="240" alt="image" src="https://github.com/user-attachments/assets/959c1ecf-0db7-4fa0-92f3-34570c1b1436" />


## Program-26
```
from datetime import date

class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    # Class Method
    @classmethod
    def fromBirthYear(cls, name, year):
        return cls(name, date.today().year - year)

    # Static Method
    @staticmethod
    def isAdult(age):
        return age > 18


person1 = Person('mayank', 21)

person2 = Person.fromBirthYear('mayank', 1996)

print(person1.age)
print(person2.age)

# Print the result
print(Person.isAdult(22))
```
<img width="416" height="267" alt="image" src="https://github.com/user-attachments/assets/b1f078f0-1c67-48c6-a00b-a25f798ff222" />

## Program-27
```
class test:
    a = 20

    def __init__(self, x):
        self.a = x

    @classmethod
    def clsTest(cls):
        print("class", cls.a)
        cls.a = 90

    @staticmethod
    def stTest():
        a = 10
        print("static", a)


print("out", test.a)

t1 = test(50)
t1.a = 40

t1.stTest()
test.clsTest()
test.stTest()

print("out", test.a)
```
<img width="347" height="275" alt="image" src="https://github.com/user-attachments/assets/05ac842b-7a11-4c82-a643-02be78caa61e" />

## Program -28
```
import heapq

def dijkstra(graph, start):
    distances = {node: float('inf') for node in graph}
    distances[start] = 0

    pq = [(0, start)]

    while pq:
        dist, node = heapq.heappop(pq)

        if dist > distances[node]:
            continue

        for neighbour, weight in graph[node]:
            new_dist = dist + weight

            if new_dist < distances[neighbour]:
                distances[neighbour] = new_dist
                heapq.heappush(pq, (new_dist, neighbour))

    return distances


graph = {
    'A': [('B', 4), ('C', 2)],
    'B': [('A', 4), ('C', 1), ('D', 5)],
    'C': [('A', 2), ('B', 1), ('D', 8)],
    'D': [('B', 5), ('C', 8)]
}

start = 'A'

result = dijkstra(graph, start)

print("Shortest distances from", start)

for node, distance in result.items():
    print(node, ":", distance)
```
<img width="451" height="265" alt="image" src="https://github.com/user-attachments/assets/99b13429-53be-49f8-a0ad-81ddd0676767" />

## Program-29
```
# Bellman-Ford Algorithm

def bellman_ford(vertices, edges, source):

    dist = [float('inf')] * vertices
    dist[source] = 0

    # Relax all edges V-1 times
    for i in range(vertices - 1):
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

    # Check for negative weight cycle
    for u, v, w in edges:
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            print("Negative weight cycle detected")
            return

    print("Vertex Distance from Source")
    for i in range(vertices):
        print(i, "\t", dist[i])


vertices = 5

edges = [
    (0, 1, -1),
    (0, 2, 4),
    (1, 2, 3),
    (1, 3, 2),
    (1, 4, 2),
    (3, 2, 5),
    (3, 1, 1),
    (4, 3, -3)
]

source = 0

bellman_ford(vertices, edges, source)
```
<img width="580" height="285" alt="image" src="https://github.com/user-attachments/assets/09504f59-fc0b-464b-ab29-748fb2b5b20d" />

## Program-30
```
# Prim's Algorithm

import heapq

def prim(graph, start):
    visited = set()
    mst = []
    min_heap = [(0, start, None)]
    total_cost = 0

    while min_heap:
        weight, node, parent = heapq.heappop(min_heap)

        if node in visited:
            continue

        visited.add(node)

        if parent is not None:
            mst.append((parent, node, weight))
            total_cost += weight

        for neighbour, w in graph[node]:
            if neighbour not in visited:
                heapq.heappush(min_heap, (w, neighbour, node))

    print("Minimum Spanning Tree:")
    for u, v, w in mst:
        print(u, "-", v, ":", w)

    print("Total Minimum Cost:", total_cost)


graph = {
    'A': [('B', 2), ('C', 3)],
    'B': [('A', 2), ('C', 1), ('D', 4)],
    'C': [('A', 3), ('B', 1), ('D', 5)],
    'D': [('B', 4), ('C', 5)]
}

prim(graph, 'A')
```
<img width="341" height="197" alt="image" src="https://github.com/user-attachments/assets/515e5c49-4f3b-4176-91d8-336bcf29de63" />

## Program-31
```
# Kruskal's Algorithm

def find(parent, i):
    if parent[i] != i:
        parent[i] = find(parent, parent[i])
    return parent[i]


def union(parent, rank, x, y):
    xroot = find(parent, x)
    yroot = find(parent, y)

    if rank[xroot] < rank[yroot]:
        parent[xroot] = yroot
    elif rank[xroot] > rank[yroot]:
        parent[yroot] = xroot
    else:
        parent[yroot] = xroot
        rank[xroot] += 1


def kruskal(vertices, edges):
    edges.sort()

    parent = [i for i in range(vertices)]
    rank = [0] * vertices

    mst = []
    total_cost = 0

    for weight, u, v in edges:
        x = find(parent, u)
        y = find(parent, v)

        if x != y:
            mst.append((u, v, weight))
            total_cost += weight
            union(parent, rank, x, y)

    print("Minimum Spanning Tree:")

    for u, v, weight in mst:
        print(u, "-", v, ":", weight)

    print("Total Minimum Cost:", total_cost)


vertices = 4

edges = [
    (2, 0, 1),
    (3, 0, 2),
    (1, 1, 2),
    (4, 1, 3),
    (5, 2, 3)
]

kruskal(vertices, edges)
```
<img width="428" height="227" alt="image" src="https://github.com/user-attachments/assets/8310d5ea-431f-4d92-9c3e-38d437c86253" />




