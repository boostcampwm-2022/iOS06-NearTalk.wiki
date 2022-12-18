# 문제 
Firebase로 로그 아웃시 SIGABRT 크래시 이슈

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8d047cd0-d6fd-4ae5-8374-6a3ba63a1292/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221218T150215Z&X-Amz-Expires=86400&X-Amz-Signature=0097eaa17b2d2c550608c8903426ee88b02d58761d47eafa291cd09c1d6afe2a&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject" />


# 원인

Firebase Authenticate 자체의 문제로 판명. (10.2.0)

# 해결

Firebase 버전을 10.3.0으로 업데이트.

## 참조
- https://github.com/invertase/react-native-firebase/issues/6725
