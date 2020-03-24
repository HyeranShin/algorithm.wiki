# cin.eof()
- 입력 값의 범위가 주어지지 않는 경우, 파일이 종료될때까지 입력받을때 사용
- bool 타입
- 파일의 끝을 의미하는 EOF를 읽게 되면, true 반환
- 콘솔 창에서는 EOF를 수동으로 넣어주어야 하는데, 윈도우 기준 Ctrl+Z가 EOF

```cpp
int main() {
    while (!cin.eof()) {    //EOF를 만날때까지 무한 입력
        cin >> n;
    }
}
```

# getline(cin, str);
- 공백을 포함하여 한줄을 입력받을 때 사용
```cpp
getline(cin, str);
```