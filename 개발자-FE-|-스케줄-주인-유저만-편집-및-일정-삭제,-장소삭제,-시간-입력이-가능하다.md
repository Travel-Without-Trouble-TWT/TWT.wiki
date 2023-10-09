앞서 Context API를 통해 로그인 여부를 파악하는 전역 상태 isLogin과 user을 이용하여 유저인지 판별한 후, 장소 삭제와 시간입력과 편집 및 수정할 수 있도록 구현하였다.

```tsx
{isLogin && schedule.memberId === user?.memberId && (
                  <button
                    className="text-gray text-sm"
                    onClick={() => setIsShowDateModal('일정편집')}
                  >
                    편집
                  </button>
                )}
```

서버 또한 HttpRequestHeader 에 JWT 토큰을 통해 동일한 유저인지 구분한다.

