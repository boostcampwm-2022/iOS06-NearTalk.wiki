# 문제 

Firebase에 등록한 계정을 회원 탈퇴를 시킬 때, 계정 삭제 실패
- 에러코드: FIRAuthErrorCodeCredentialTooOld

# 원인

회원 탈퇴는 보안상 민감한 작업이기 때문에 재인증이 필요
- 참조: https://firebase.google.com/docs/auth/ios/manage-users#re-authenticate_a_user

# 해결

탈퇴 시, 애플 계정을 통한 재인증 단계 추가

1. 회원 탈퇴시, ASAuthorizationController를 통해 애플 로그인을 통해, 아이디 토큰을 받음
2. Firebase에 1)에서 받은 토큰을 가지고 재인증 요청
3. 재인증 성공시, Firebase에 계정 삭제 요청