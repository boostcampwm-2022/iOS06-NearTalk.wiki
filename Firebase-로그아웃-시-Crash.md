# 문제 

Firebase로 로그 아웃시 SIGABRT 크래시 이슈

# 원인

Firebase Authenticate 자체의 문제로 판명. (10.2.0)

# 해결

Firebase 버전을 10.3.0으로 업데이트.

## 참조
- https://github.com/invertase/react-native-firebase/issues/6725
