장소마다 유저가 리뷰를 작성하면서 별점을 주었을 때, 평균 별점을 어떻게 매겨야 할지 고민하다가 
Place 엔티티 내에 누적 별점과 별점 / 리뷰 개수 로 총 평균 별점을 계산하는 방법으로 진행했다.

```java
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Entity
public class Place {
    // ... 

    private int reviewNum; // 리뷰 개수
    private double totalStar;
    private double star;

    public void updateAverageRating(double newStar) {
        this.totalStar += newStar;
        double average = totalStar / this.reviewNum;

        DecimalFormat decimalFormat = new DecimalFormat("#.#");
        String formattedAverage = decimalFormat.format(average);
        this.star = Double.parseDouble(formattedAverage);
    }

    public void addReview() {
        this.reviewNum++;
    }
}
```