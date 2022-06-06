`-` Line and circle detection

### Reference
- [영상의 특징 추출 - 허프 변환 : 직선 검출](https://velog.io/@redorangeyellowy/ch06-%EC%98%81%EC%83%81%EC%9D%98-%ED%8A%B9%EC%A7%95-%EC%B6%94%EC%B6%9C-%ED%97%88%ED%94%84-%EB%B3%80%ED%99%98-%EC%A7%81%EC%84%A0-%EA%B2%80%EC%B6%9C)
- [[Youtube] Hough Line Transform](https://www.youtube.com/watch?v=TYD1nUD8VOQ&ab_channel=%EB%A9%88%EC%B6%A4%EB%B3%B4%EB%8B%A8%EC%B2%9C%EC%B2%9C%ED%9E%88%EB%9D%BC%EB%8F%84)
- [Hough Line Transform 구현](https://webnautes.tistory.com/1041)

<br>

## 허프 변환(Hough Transform) 직선 검출
- 2차원 영상 좌표에서의 직선의 방정식을 파라미터(parameter) 공간으로 변환하여 직선을 검출하는 알고리즘
- 영상 좌표계에서의 한 점이 파라미터 공간에서는 `직선`으로 표현

`-` 축적 배열 (accumulation array)
- 파라미터 공간에서, 직선 성분 원소에 대응 되는 값들을 1씩 증가시킨 배열

`-` 좌표계 변환
- 직선의 방정식 y = ax + b을 사용할 경우, y축과 평행한 수직선을 표현할 수 없음
- 직선 기울기에 따라 파라미터 a의 범위가 매우 넓음  

➡️ `극좌표계`에서 직선의 방정식을 표현  

![image](https://user-images.githubusercontent.com/89339223/172154081-907f8409-73c7-47c7-b99c-7245f313fa59.png)

<br>

## Code
- [허프 변환](https://opencv-python.readthedocs.io/en/latest/doc/25.imageHoughLineTransform/imageHoughLineTransform.html)

### cv2.HoughLines(parameter)
- image : 입력 엣지 영상 (canny edge detector의 출력 영상)
- rho : 축적 배열에서 rho 값의 간격, 1.0일 경우 1픽셀 간격으로 표현
- theta : 축적 배열에서 
