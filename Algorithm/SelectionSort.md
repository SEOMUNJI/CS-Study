# 선택 정렬 (Selection Sort)

## Abstract


Selection Sort는 Bubble Sort과 유사한 알고리즘

해당 순서에 원소를 넣을 위치는 이미 정해져 있고, 어떤 원소를 넣을지 선택하는 알고리즘

Selection Sort는 배열에서 **해당 자리를 선택하고 그 자리에 오는 값을 찾는 것**

## Process (Ascending)


1. 주어진 배열 중에 최소값을 찾는다.
2. 그 값을 맨 앞에 위치한 값과 교체한다. (pass)
3. 맨 처음 위치를 뺀 나머지 배열을 같은 방법으로 교체한다.

## Python Code (Ascending)


```jsx
def selection_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr

# 사용 예시
numbers = [64, 25, 12, 22, 11]
print("정렬 전:", numbers)
print("정렬 후:", selection_sort(numbers))
```

1. 우선, 위치(index)를 선택해준다.
2. i+1번째 원소부터 선택한 위치(index)의 값과 비교를 시작
3. 오름차순이므로 현재 선택한 자리에 있는 값보다 순회하고 있는 값이 작다면, 위치(index)를 갱신
4. ‘2’번 반복문이 끝난 뒤에는 indexMin에 ‘1’번에서 선택한 위치(index)에 들어가야하는 값의 위치(index)를 갖고 있으므로 서로 교환(swap) 해준다.

## 시간복잡도

데이터의 개수가 n개라고 했을 때,

- 첫 번째 회전에서의 비교횟수 : 1 ~ (n-1) ⇒ n-1
- 두 번째 회전에서의 비교횟수 : 2 ~ (n-1) ⇒ n-2
    
    …
    
- `(n-1) + (n-2) + … + 2 + 1 ⇒ n(n-1)/2`

비교하는 것이 상수 시간에 이루어진다는 가정 아래, n개의 주어진 배열을 정렬하는데 O(n^2) 만큼의 시간이 걸린다. 최선, 평균, 최악의 경우 **시간복잡도 = O(n^2)** 으로 동일

## 공간복잡도

주어진 배열 안에서 교환(swap)을 통해, 정렬이 수행되므로 O(n)

## 장점

- Bubble sort와 마찬가지로 알고리즘이 단순
- 정렬을 위한 비교 횟수는 많지만, Bubble Sort에 비해 실제로 교환하는 횟수는 적기 때문에 많은 교환이 일어나야 하는 자료상태에서 비교적 효율적
- Bubble Sort와 마찬가지로 정렬하고자 하는 배열 안에서 교환하는 방식, 다른 메모리 공간을 필요로 하지 않음 ⇒ 제자리 정렬(in-place sorting)

## 단점

- 시간복잡도가 O(n^2)으로, 비효율적
- **불안정 정렬(Unstable Sort)**