```tsx
<span className="font-bold text-2xl text-white">
                D
                {Math.ceil(
                  (new Date(schedule.startAt) - new Date()) / (1000 * 3000 * 24)
                ) > 0
                  ? '+' +
                    Math.ceil(
                      (new Date() - new Date(schedule.startAt)) /
                        (1000 * 3000 * 24)
                    )
                  : '-day'}
              </span>
```

- D-일수
- D-day
- D+일수

로 구분지어 데이터 랜더링