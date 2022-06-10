`-` Connected component analysis, Contour detection

## 레이블링
### 이진 영상의 블랍 단위 분석 방법
- 블랍(blob)이란 이진 영상에서 True (1 또는 255)의 값을 가지고 있는 연결된 픽셀들의 그룹을 의미함  
(Blob : collection of white pixels connected to each other)
- 이진 영상에서 개별 블랍의 크기와 모양 정보를 이용하여 객체의 특징을 분석할 수 있음
- 이진 영상에서 블랍 단위 분석을 위한 방법에는 `레이블링`과 `외곽선 검출` 방법이 있음

### 레이블링과 외곽선 검출 기법
`-` 레이블링
- 연결되어 있는 True 픽셀들에 고유한 번호를 지정
- 영역 기반의 모양 분석이 가능함
- OpenCV 3.x 버전부터 레이블링 관련 함수 제공

`-` 외곽선 검출(contour detection)
- 각 객체의 외곽선 좌표들을 검출
- 외곽선 기반의 모양 분석 기법
- 다양한 외곽선 처리 함수들을 활용 가능

![image](https://user-images.githubusercontent.com/89339223/173015643-ff34464b-c795-4f0d-a02c-27e61091986a.png)

### 레이블링(labeling) 이란?
- 이진 영상에서 연결되어 있는 True 픽셀들에 고유한 번호를 지정 (Connected component analysis)
- 픽셀들의 연결 관계  
➡️ 4-이웃 연결 관계 (4-neighborhood connectivity)  
➡️ 8-이웃 연결 관계 (8-neighborhood connectivity)

### 레이블링 알고리즘의 입력과 출력

![image](https://user-images.githubusercontent.com/89339223/173016125-214a5803-d201-4725-a49b-9c230e5988b7.png)

- 배경은 0, 이외의 non-zero 객체별로 번호 지정

### 레이블링 함수
`-` cv2.connectedComponents(parameter)
- `image` : 8비트 1채널 영상
- `labels` : 레이블 맵 행렬, 입력영상과 같은 크기, `numpy.ndarray`
- `connectivity` : 4 또는 8, 기본값은 8
- `ltype` : labels 타입, cv2.CV_32S 또는 cv2.CV_16S, 기본값은 cv2.CV_32S
- `Retval` : 객체 개수, N을 반환하면 0부터 N-1까지의 레이블이 존재하며, 0은 배경을 의미함  
➡️ `실제 흰색 블랍의 수는 N-1개`

### 블랍의 정보를 함께 반환하는 레이블링 함수
`-` cv2.connectedComponentsWithStats(parameter)
- `image` : 8비트 1채널 영상
- `labels`: 레이블 맵 행렬, 입력영상과 같은 크기, `numpy.ndarray`
- `stats` : 각 블랍의 바운딩 박스와 픽셀 개수 정보를 담은 행렬, numpy.ndarray.shape=(N, 5), dtype=numpy.int32
- `Centroids` : 각 블랍의 무게 중심 위치 정보를 담은 행렬, numpy.ndarray.shape=(N, 2), dtype=numpy.float64
- `ltype` : labels 타입, cv2.CV_32S 또는 cv2.CV_16S, 기본값은 cv2.CV_32S

### cv2.connectedComponentsWithStats 실행 결과 예시
retval, labels, stats, centroids = cv2.connectedComponentsWithStats(src)

![image](https://user-images.githubusercontent.com/89339223/173028402-ffdb718f-d2e5-4110-a079-6f0e3c1a0947.png)

- 배경의 개수가 38이 아니라 40인 것 같음
- 3번 객체의 개수가 14가 아니라 13인 것 같음

### 키보드 영상에서 문자 영역 분할 예제
```python
import cv2

src = cv2.imread("sources/lec17/lec17_keyboard.bmp", cv2.IMREAD_GRAYSCALE)

_, src_bin = cv2.threshold(src, 0, 255, cv2.THRESH_OTSU)
cnt, labels, stats, centroids = cv2.connectedComponentsWithStats(src_bin)

dst = cv2.cvtColor(src, cv2.COLOR_GRAY2BGR)

for i in range(1, cnt):
    (x, y, w, h, area) = stats[i]

    if area < 20:
        continue

    cv2.rectangle(dst, (x, y, w, h), (0, 255, 255))

cv2.imshow("src", src)
cv2.imshow("src_bin", src_bin)
cv2.imshow("dst", dst)

cv2.waitKey(0)
```

![image](https://user-images.githubusercontent.com/89339223/173031901-11dd54c7-e9be-48fc-8c95-68b56fb33945.png)

<br>

## 외곽선 검출
### 외곽선 검출이란?
- 블랍의 외곽선 좌표들을 찾는 방법
- 외곽선은 contour라고도 불리며, connectivity 정보를 포함한다는 점에서 경계(edge)와 다름
- Contour detection, countour tracking, boundary tracking 등의 용어로 불리기도 함
- 옵션을 주는 방법에 따라서 블랍의 `바깥쪽`과 `안쪽` 외곽선들을 `계층 구조`로 표현 가능

### 외곽선 객체 하나의 표현 방법
- 데이터 타입 : numpy.ndarray
- shape=(K, 1, 2) (K는 외곽선 좌표 개수)
- dtype=numpy.int32

### 여러 외곽선 표현 방법
- 객체 하나의 외곽선을 원소들로 가지는 리스트
- 리스트의 길이는 전체 외곽선 개수

### 외곽선 검출 함수
`-` cv2.findContours(parameter)
- `image` : 입력 영상, non-zero 픽셀을 객체로 간주함
- `mode` : 외곽선 검출 모드, `cv2.RETR_`로 시작하는 상수
- `method` : 외곽선 근사화 방법, `cv2.CHAIN_APPROX_`로 시작하는 상수
- `contours` : 검출된 외곽선 좌표, numpy.ndarray로 구성된 리스트  
contours[i].shape=(K, 1, 2), contours[i].dtype=numpy.int32
- `hierachy` : 외곽선 계층 정보, numpy.ndarray.shape=(1, N, 4), dtype=numpy.int32  
hierarchy[0, i, 0]~hierarchy[0, i, 3]이 순서대로 next, prev, child, parent 외곽선 인덱스를 가리킴  
child는 대표값 하나만 가짐, 해당 외곽선이 없을 경우 -1

![image](https://user-images.githubusercontent.com/89339223/173033359-d2c471cc-2ff8-4dc6-8f58-e2971df7d976.png)

### 외곽선 검출 함수의 `mode` 옵션
