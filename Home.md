Welcome to the algorithm wiki!

- [Map 컨테이너](Map-컨테이너)
- [입력 관련](입력-관련)
- [Sort 알고리즘](Sort-알고리즘)

### set vs map
- set: 중복 없이 key만 가짐
- map: 중복 없이 key와 value를 가짐
- 공통점: key를 기준으로 자동 정렬

### convert set to vector
```cpp
vector<string> inputVec(inputSet.size());
copy(inputSet.begin(), inputSet.end(), inputVec.begin());
```