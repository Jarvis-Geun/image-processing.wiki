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

- [허프 변환](https://opencv-python.readthedocs.io/en/latest/doc/25.imageHoughLineTransform/imageHoughLineTransform.html)
- [OpenCV docs](https://docs.opencv.org/3.4/dd/d1a/group__imgproc__feature.html#:~:text=%E2%97%86-,HoughLines(),-void%20cv%3A%3AHoughLines)

### cv2.HoughLines(parameter)  
➡️ 허프 변환을 이용한 직선 검출 함수
- `image` : 입력 엣지 영상 (canny edge detector의 출력 영상)
- `rho` : 축적 배열에서 rho 값의 간격, 1.0일 경우 1픽셀 간격으로 표현
- `theta` : 축적 배열에서 theta 값의 간격, np.pi / 180일 경우 1도 간격으로 표현
- `threshold` : 축적 배열에서 직선으로 판단한 임계값
- `lines` : 직선 파라미터(rho, theta) 정보를 담고 있는 numpy.ndarray, shape=(N, 1, 2), dtype=numpy.float32
- `srn, stn` : 멀티 스케일 허프 변환에서 rho 해상도와 theta 해상도를 나누는 값, 기본값은 0을 사용할 경우 일반 허프 변환 수행
- `min_theta, max_theta` : 검출할 선분의 최소, 최대 theta 값

### cv2.HoughLinesP(parameter)  
➡️ 확률적 허프 변환을 이용한 직선 검출 함수
- `image` : 입력 엣지 영상 (canny edge detector의 출력 영상)
- `rho` : 축적 배열에서 rho 값의 간격, 1.0일 경우 1픽셀 간격으로 표현
- `theta` : 축적 배열에서 theta 값의 간격, np.pi / 180일 경우 1도 간격으로 표현
- `threshold` : 축적 배열에서 직선으로 판단한 임계값
- `lines` : 선분의 시작과 끝 좌표(x1, y1, x2, y2) 정보를 담고있는 numpy.ndarray, shape=(N, 1, 4), dtype=numpy.int32
- `minLineLength` : 검출할 선분의 최소 길이
- `maxLineGap` : 하나의 직선으로 간주할 엣지들의 최대 점 간격

### 실습 예제
```python
# 확률적 허프 변환을 이용한 직선 검출 예제

import cv2
import numpy as np

src = cv2.imread('sources/lec14/lec14_building.jpg', cv2.IMREAD_GRAYSCALE)

edges = cv2.Canny(src, 50, 150)
lines = cv2.HoughLinesP(edges, 1.0, np.pi / 180., 160,
                        minLineLength=50, maxLineGap=5)

# edges를 bgr 형태로 바꿔주지 않으면 line을 그려도 흑백으로 출력됨
dst = cv2.cvtColor(edges, cv2.COLOR_GRAY2BGR)

if lines is not None:
    for i in range(lines.shape[0]):
        pt1 = (lines[i][0][0], lines[i][0][1])  # 시작점 좌표
        pt2 = (lines[i][0][2], lines[i][0][3])  # 끝점 좌표
        cv2.line(dst, pt1, pt2, (0, 0, 255), 2, cv2.LINE_AA)

cv2.imshow("src", src)
cv2.imshow("dst", dst)
cv2.imwrite("results/lec14/houghP_src.jpg", src)
cv2.imwrite("results/lec14/houghP_dst.jpg", dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

<br>

## 허프 변환 : 원 검출
![image](https://user-images.githubusercontent.com/89339223/172162495-73cba82a-a03b-4136-ad46-2246cda09a55.png)  
`-` 원의 방정식
- 파라미터 a, b, c에 대한 3차원 축적 공간을 구성할 경우, 처리시간이 너무 오래 걸리게 됨
- 이를 보완하기 위하여, 원의 중심을 먼저 찾고 반지름을 검출하는 Hough gradient method를 사용함

`-` Hough gradient method
- 입력영상과 동일한 2차원 평명 공간에서 축적 영상을 생성
- 엣지 픽셀에서 gradient를 계산하고, gradient 방향으로 직선을 그리면서 값을 누적
- 원의 중심을 먼저 찾고, 적절한 반지름의 크기를 검출
- 여러 개의 동심원을 검출하지 못한다는 단점 존재  
<img src='https://user-images.githubusercontent.com/89339223/172162804-9bbd32f9-2438-4db5-8de7-719b09328be0.png' width=200>

<br>

### cv2.HoughCircles(parameter)
- `image` : 입력 영상 (엣지 영상이 아닌 일반 영상)  
➡️ 원 검출 함수는 엣지 픽셀에서 `그래디언트를 계산`해야 하기 때문에, 함수 내부에서 canny edge detection을 수행함
- `method` : OpenCV 4.2 이하에서는 `cv2.HOUGH_GRADIENT`만 지정 가능
- `dp` : 입력 영상과 축적 배열의 크기 비율, 1이면 동일 크기, 2이면 축적 배열의 가로 / 세로 크기가 입력 영상의 절반
- `minDist` : 검출된 원 중심점들의 최소 거리
- `circles` : (cx, cy, r) 정보를 담은 numpy.ndarray, shape=(1, N, 3), dtype=numpy.float32
- `param1` : canny edge detection 과정에 사용되는 높은 임계값
- `param2` : 축적 배열에서 원 검출을 위한 임계값
- `minRadius, maxRadius` : 검출할 원의 최소 / 최대 반지름 길이

<br>

### 실습 예제
- [lec14_HoughCircles.py](https://github.com/Jarvis-Geun/image-processing/blob/main/lec14/lec14_HoughCircles.py)