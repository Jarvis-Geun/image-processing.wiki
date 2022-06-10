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
