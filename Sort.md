# Sort
- C++ STL에서 제공하는 알고리즘
- <algorithm> 헤더파일에 속해있음
- sort(start, end)를 이용하여 [start, end) 범위의 인자를 정렬
- default는 오름차순
- quick sort 기반으로 구현되어 있음
- 평균 시간복잡도는 n log n

### 사용법
- sort(arr, arr+n);
- sort(vec.begin(), vec.end());
- sort(vec.begin(), vec.end(), cmp); → 사용자 정의 함수
- sort(vec.begin(), vec.end(), greater<자료형>());
- sort(vec.begin(), vec.end(), less<자료형>());

#### 사용자 정의 함수 예시
```cpp
class Student {
public:
    string name;
    int age;
    Student(string name, int age):name(name), age(age) {}
};

bool cmp(Student a, Student b) {
    if(a.name == b.name) { // 이름이 같으면 나이가 적은 순
        return a.age < b.age;
    } else { // 이름이 다르면 이름 사전 순
        return a.name < b.name;
    }
}
```

#### 연산자 오버로딩 예시
```cpp
class Student {
public:
    string name;
    int age;
    Student(string name, int age):name(name), age(age) {}

    bool operator<(Student s) const {
        if(this->name == s.name) {
            return this->age < s.age;
        } else {
            return this->name < s.name;
        }
    }
};
```