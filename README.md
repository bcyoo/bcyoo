# C#·WPF Windows 응용프로그램 개발자 | 실시간 영상 처리·장비 제어·C++ 네이티브 연동

C#·WPF로 CCTV 영상 관제 프로그램과 교육용 원격 제어 소프트웨어를 개발해 왔습니다.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logoColor=white)

[**실무 경력과 문제 해결 사례 · Notion ↗**](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)

## 대표 개인 프로젝트

### [FrameBridge](https://github.com/bcyoo/FrameBridge) · Windows ↔ Android 화면 전송

PC에서 고른 창을 태블릿으로 보내면서 태블릿 화면도 PC에서 볼 수 있습니다.<br>
두 기기에서 같은 C++ 코드로 화면을 32×32픽셀씩 비교하고, 바뀐 영역만 JPEG로 압축해 보냅니다.

[소스코드](https://github.com/bcyoo/FrameBridge) · [실험 보고서 PDF](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/FrameBridge-v1.0.0-report.pdf) · [개발 과정과 코드 설명](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680548009c1fbc372d096)

<a href="https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/preview.png"><img src="https://raw.githubusercontent.com/bcyoo/FrameBridge/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/preview.png" width="620" alt="FrameBridge v1.0 Windows 실행 화면. 왼쪽 합성 파형의 노란 영역을 전송해 오른쪽 파형을 복원한 모습"></a>

**Windows 앱 실행 화면** · 같은 PC에서 합성 파형을 주고받았습니다.<br>
왼쪽의 노란 칸이 바뀐 영역이고, 오른쪽이 수신한 데이터로 복원한 화면입니다.

#### PC와 태블릿에서 측정한 결과

Windows PC와 Galaxy Tab S9 FE를 USB로 연결해 1280×720으로 전송했습니다.

| 전송 방향 | 단방향 | 동시 양방향 | 양방향 응답 시간 p95 |
| --- | ---: | ---: | ---: |
| Windows → Android | 21.62 fps | **20.81 fps** | 37.77 ms |
| Android → Windows | 27.62 fps | **28.18 fps** | 10.80 ms |

응답 시간은 프레임이 송신 큐에 들어간 뒤 화면 갱신 응답(ACK)을 받기까지 잰 값입니다.<br>표의 p95는 약 8초씩 두 번 측정한 95백분위수의 평균입니다.

<details>
<summary><strong>화면을 주고받는 순서와 소스코드</strong></summary>

한 TCP/TLS 연결에서 두 방향의 프레임 번호를 따로 관리해 한쪽만 송신을 멈출 수 있습니다.<br>
상대 기기가 화면 갱신을 확인해 주면 그 프레임을 다음 비교 기준으로 씁니다.

<img src="https://raw.githubusercontent.com/bcyoo/bcyoo/main/assets/portfolio/framebridge-transfer.png" width="615" alt="Windows의 DesktopStream에서 Android의 TileDecoder로, Android의 MobileStream에서 WPF의 MobileReceiver로 보내는 두 경로와 ACK 처리">

- **Windows**　창은 Windows Graphics Capture로, 모니터는 WGC·DXGI·GDI 중 하나로 캡처합니다.
- **Android**　MediaProjection과 ImageReader로 받은 화면을 JNI에서 행·픽셀 간격에 맞춰 읽습니다.
- **C++**　x64는 SSE2, ARM은 NEON으로 타일을 비교합니다.<br>변경 면적이 60% 이상이거나 영역이 64개를 넘으면 전체 화면을 한 장으로 보냅니다.
- **복구**　양쪽의 기준 프레임이 다르면 전체 화면을 다시 요청합니다.

[Mermaid 원본](https://github.com/bcyoo/bcyoo/blob/main/assets/portfolio/framebridge-transfer.mmd) · [타일 비교](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/native/regions.h) · [PC 송신](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/src/Peer/DesktopStream.cs) · [태블릿 송신](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/android/src/main/java/lab/frame/MobileStream.java) · [통신 규격](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/design.md)

</details>

<details>
<summary><strong>최적화 전후 비교</strong> · 같은 장면에서 두 방향의 지연이 달라진 구간</summary>

같은 실행 파일에서 기존 방식과 개선 방식을 번갈아 실행했습니다.

- **태블릿 송신**　같은 화면을 건너뛰자 변경 영역이 없는 패킷이 두 구간 합계 660건에서 0건으로 줄었습니다.<br>응답 시간 p95는 17.08ms에서 10.80ms로 줄었습니다.
- **PC 송신**　프로세스 CPU 사용량은 35.45%에서 32.03%로 줄었습니다.<br>반면 응답 시간 p95는 27.07ms에서 37.77ms로 늘었습니다. 인코딩 이후 ACK를 기다리는 구간에서 차이가 컸습니다.

[단계별 측정 결과](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/performance.md) · [측정 데이터 CSV](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/metrics-v1.0.csv) · [자동 검사](https://github.com/bcyoo/FrameBridge/actions/runs/52696338443)

</details>

<details>
<summary><strong>두 기기에서 받은 화면</strong> · v0.8 실기기 시험, 768×432</summary>

| 태블릿에서 받은 PC 시험 창 | PC에서 받은 태블릿 시험 화면 |
| --- | --- |
| <a href="https://raw.githubusercontent.com/bcyoo/FrameBridge/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/windows-to-android.png"><img src="https://raw.githubusercontent.com/bcyoo/FrameBridge/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/windows-to-android.png" width="364" alt="태블릿에서 그린 Windows 파형"></a> | <a href="https://raw.githubusercontent.com/bcyoo/FrameBridge/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/android-to-windows.png"><img src="https://raw.githubusercontent.com/bcyoo/FrameBridge/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/android-to-windows.png" width="364" alt="PC에서 복원한 Android 막대그래프"></a> |

[실기기 시험 기록](https://github.com/bcyoo/FrameBridge/blob/c1dd64b25b808a03a9acb4cfcf38e60eed26d317/docs/device-report.md) · 위의 720p 성능 수치는 v1.0에서 따로 측정했습니다.

</details>

### [VisionDesk](https://github.com/bcyoo/VisionDesk) · 다중 카메라 영상 관제 및 분석

한 카메라에서 움직임이 감지된 순간을 다른 카메라 영상과 나란히 볼 수 있습니다.<br>
타임라인에서 시각을 고르면 각 파일의 녹화 시작 시각에 맞춰 재생 위치를 계산합니다.

[소스코드](https://github.com/bcyoo/VisionDesk/tree/v1.0.0) · [Windows 배포본](https://github.com/bcyoo/VisionDesk/releases/tag/v1.0.0) · [시험 보고서 PDF](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/VisionDesk-v1.0.pdf) · [구현 과정과 시험 기록](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680db9da9d98a572182cd)

<a href="https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/preview.png"><img src="https://raw.githubusercontent.com/bcyoo/VisionDesk/66d34136d11ed251ed63acf91bc7c43b920332e8/docs/preview.png" width="620" alt="VisionDesk v1.0의 WPF 실행 화면. 합성 영상 네 채널이 3초에 맞춰져 있고 첫 채널에서 움직임을 감지한 모습"></a>

**4채널 재생 화면** · 주황색 표시는 움직임이 시작된 시각, 흰색 선은 현재 재생 시각입니다.<br>
‘다음 이벤트로 이동’을 누르면 네 화면이 함께 바뀝니다.

- **영상 재생**　C++·FFmpeg로 녹화 시각에 맞는 프레임을 찾아 Direct3D 11과 WPF로 출력
- **영상 관리**　Go·gRPC 서버와 MySQL·sqlc로 녹화 구간 조회, 끊긴 RTSP 채널만 재연결
- **장비 제어**　가상 ONVIF 카메라의 PTZ 조이스틱 제어와 프리셋 복원
- **영상 분석**　OpenCV로 관심 영역 안의 움직임 감지, 차량·보행자 추적과 번호판 OCR

#### 16채널 처리 성능 · 1280 × 720

기존에는 디코딩한 영상을 WPF 비트맵으로 만든 뒤 GPU에 보내기 전에 픽셀을 한 번 더 복사했습니다.<br>
채널별로 버퍼를 재사용해 중간 비트맵을 만드는 과정과 추가 복사를 없앴습니다.

| 측정 항목 | 비트맵 복사 | 버퍼 재사용 | 변화 |
| --- | ---: | ---: | ---: |
| 처리 시간 p95 | 42.08 ms | **27.85 ms** | 33.8% 단축 |
| 최대 메모리 | 677 MiB | **463 MiB** | 31.6% 감소 |
| 초당 처리량 | 26.41묶음 | **40.09묶음** | 51.8% 증가 |
| 평균 CPU 사용률 | 43.6% | 49.2% | 5.6%p 증가 |

합성 H.264 파일 하나를 디코더 16개로 각각 열고 두 방식 모두 최대 속도로 5초씩 실행했습니다.<br>
한 묶음은 같은 시각의 영상 16장입니다. 요청부터 WPF에 전달할 때까지 걸린 시간을 쟀습니다.

<details>
<summary><strong>녹화 시각 동기화와 FFmpeg 탐색</strong> · 파일별 시작 시각과 프레임 속도가 다를 때</summary>

MP4 예제에서 1번 카메라는 0초에, 4번은 2초에 녹화를 시작합니다.<br>
타임라인에서 3초를 선택하면 1번 파일은 3초, 4번 파일은 1초로 이동합니다.

- **프레임 선택**　뒤로 가거나 0.5초를 넘겨 건너뛸 때는 이전 키프레임으로 이동합니다.<br>표시 시각(PTS)이 목표 시각에 도달한 첫 프레임까지 순서대로 읽습니다.
- **연속 탐색**　이전 요청을 취소하고 화면을 갱신하기 직전에 요청 번호를 확인합니다.<br>늦게 도착한 프레임은 버리고 녹화 구간이 없는 채널은 비워 둡니다.
- **검증**　10·15·25·30fps 파일을 각각 5회씩 탐색했습니다.<br>20건 모두 목표 시각과 PTS의 차이가 100ms 미만이었습니다.

[녹화 구간 조회](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/server/library.go) · [재생 요청 관리](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/src/Workspace.cs) · [네이티브 디코더](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/native/decoder.cpp) · [시스템 구성도](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/design.md)

</details>

<details>
<summary><strong>Direct3D 11 출력과 버퍼 재사용</strong> · 해상도와 채널 수에 따른 처리 시간</summary>

WPF가 표시 중인 프레임을 덮어쓰지 않도록 표시용 버퍼와 다음 프레임을 쓸 버퍼를 분리했습니다.<br>
FFmpeg가 CPU에서 채운 BGRA 버퍼를 GPU에 올리고, D3D9Ex와 공유한 표면을 WPF의 D3DImage에 연결했습니다.

| 시험 조건 | 기존 p95 | 개선 후 p95 |
| --- | ---: | ---: |
| 720p · 4채널 | 15.45 ms | 5.68 ms |
| 720p · 9채널 | 31.94 ms | 16.50 ms |
| 720p · 16채널 | 42.08 ms | 27.85 ms |
| 1080p · 4채널 | 26.63 ms | 15.73 ms |

Core i5-13400F · GeForce RTX 3050 · Windows 11 x64<br>
p95는 측정한 묶음의 95%가 이 시간 안에 처리됐다는 뜻입니다. 모니터의 최종 표시 시간은 제외했습니다.

[버퍼 관리](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/src/Media.cs) · [공유 텍스처](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/native/surface.cpp) · [측정 코드](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/src/Benchmark.cs) · [원본 CSV](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/benchmark.csv)

</details>

<details>
<summary><strong>객체 추적과 번호판 인식</strong> · 합성 도로 영상 분석 화면</summary>

<a href="https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/traffic.png"><img src="https://raw.githubusercontent.com/bcyoo/VisionDesk/66d34136d11ed251ed63acf91bc7c43b920332e8/docs/traffic.png" width="620" alt="합성 도로 영상에서 차량과 보행자를 추적하고 번호판 4702와 횡단 검토 시각을 표시한 VisionDesk 실행 화면"></a>

**분석 결과 재생** · 0초에 번호판 4702를 읽고 주정차(5.9초)와 횡단(6.5초) 검토 지점을 표시했습니다.

- **객체 추적**　합성 이미지 5,760장으로 학습한 소형 탐지 모델을 ONNX Runtime으로 실행했습니다.<br>연속된 프레임에서 탐지 상자가 겹치는 비율(IoU)로 같은 객체를 추적했습니다.
- **번호판 OCR**　영상을 흐리게 하고 밝기를 80%로 낮추자 고정 임계값으로는 숫자를 읽지 못했습니다.<br>각 번호판의 밝기를 기준으로 테두리를 찾고 선명한 숫자와 흐린 숫자 모양을 모두 대조했습니다.
- **검증 범위**　네 자리 숫자 181건 중 145건이 일치했습니다. 탐지 단계에서 36건을 놓쳤고 오탐은 20건이었습니다.<br>같은 합성 영상으로 조정한 결과입니다. 실제 도로와 한글 번호판은 시험하지 않았습니다.

[모델 학습](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/analysis/train.py) · [추적과 OCR](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/analysis/roads.py) · [검증 기록](https://github.com/bcyoo/VisionDesk/blob/v1.0.0/docs/verification.md)

</details>

## 기타 개인 프로젝트

| 프로젝트 | 주요 구현 | Windows x64 |
| --- | --- | --- |
| [**DeviceHub**](https://github.com/bcyoo/DeviceHub) | 모의 장비의 응답 유실 후 명령 재전송과 중복 실행 방지 시험 | [배포본](https://github.com/bcyoo/DeviceHub/releases/latest) |
| [**LiveCaption**](https://github.com/bcyoo/LiveCaption) | 모의 음성 스트림 전환 시 자막과 사용량의 중복 검사 | [배포본](https://github.com/bcyoo/LiveCaption/releases/latest) |

## 실무 경험

<details>
<summary><strong>보은전자방송통신</strong>　Windows·Android 화면 공유 · 원격 제어 · 음성 인식 · 녹화</summary>

**기술개발연구소 주임연구원**　·　2023.05 – 현재

- **일반 수업**　Windows 프로그램 3종과 Android 앱 2종 개발, 교사와 학생 간 양방향 화면 공유 구현
- **그룹 수업**　C#·.NET 8·WPF(MVVM) 기반 Windows 프로그램 4종 개발
- **개발·운영**　신규 기능 개발 및 유지보수, 학교 현장의 네트워크 장애 대응과 릴리스 관리

### Windows·Android 화면 공유와 네이티브 메모리 관리

- **Android 13**　일부 태블릿에서 행 끝에 패딩이 있을 때만 유효 픽셀을 재사용 버퍼에 복사해 화면 밀림 해결
- **JNI 메모리 누수**　송출 재개 시 기존 버퍼를 해제하지 않고 포인터를 덮어쓰는 문제 발견<br>별도 개발 브랜치에서 `std::unique_ptr`로 버퍼를 관리하고 마지막 프레임 처리 후 해제
- **실기기 검증**　교사 PC와 갤럭시탭의 연결 시험에서 **버퍼 11개가 각각 한 번씩 해제**된 것을 실제 앱 로그로 확인

<details>
<summary><strong>화면 캡처와 JPEG 전송, WPF·OpenGL ES 부분 갱신</strong></summary>

![SDK에서 변경 영역을 JPEG로 전송하고 교사 PC에서 좌표와 행 간격에 맞춰 해당 영역만 복사하는 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/screen-sharing.png)

*예시 데이터로 재구성한 화면 전송 과정*

- **Windows 캡처**　C++/CLI로 Direct3D 11·DXGI 캡처 모듈 연동. DXGI 초기화 실패 시 모듈이 GDI로 전환
- **Android 캡처**　MediaProjection과 VirtualDisplay로 화면을 캡처하고 ImageReader에서 얻은 프레임을 JNI로 전달
- **JNI 버퍼 검사**　`RowStride`가 `PixelStride`의 배수여도 행 끝에 패딩이 있으면 다음 줄의 픽셀로 읽히는 문제 확인<br>색상 변환이 필요 없는 4바이트 픽셀은 `RowStride`가 `화면 너비 × 4바이트`와 일치할 때만 원본 버퍼 사용
- **C++ SDK의 전송 방식**　이전 프레임과 비교한 변경 면적에 따라 일부 영역 또는 전체 화면을 JPEG로 압축해 전송
- **WPF 부분 갱신**　`Dispatcher`로 UI 스레드에 갱신을 요청하고 `WriteableBitmap`을 잠근 뒤 변경 좌표와 두 버퍼의 행 간격에 맞춰 필요한 픽셀만 한 줄씩 복사<br>`WriteableBitmap.AddDirtyRect`로 갱신 범위 지정
- **OpenGL ES**　JNI의 `DirectByteBuffer`로 받은 변경 영역을 `glTexSubImage2D`로 갱신<br>첫 전체 프레임 수신 후 순번을 확인하며 변경분을 누적하고, Surface 재생성 시 마지막 화면 복원

[Notion에서 화면 밀림 원인과 렌더링 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb6352680c29654d56775df68a3)

</details>

<details>
<summary><strong>JNI 버퍼 소유권과 프레임 처리 중 송출 중지 시험</strong></summary>

- **소유권 확인**　ADB로 PSS와 네이티브 힙 사용량을 측정하고 버퍼별 생성·해제 기록 대조<br>송출 중지 시 SDK는 참조만 끊고 앱이 메모리 해제를 맡는 구조 확인
- **스레드 동기화**　프레임 처리 객체에 RAII를 적용하고 프레임 처리와 송출 중지에 같은 `std::mutex` 사용<br>SDK에서 버퍼 분리 중 예외가 발생하면 앱이 소유권 유지
- **갤럭시탭 C++ 모사 시험**　SDK 동작을 모사한 환경에서 송출 시작·중지 5회와 화면 회전, 대상 전환을 거친 뒤 버퍼 9개 모두 해제 확인<br>프레임 처리 도중 들어온 중지 요청이 처리 완료까지 대기하는지 검증

[Notion에서 스레드별 처리 순서와 시험 결과 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb635268061a666f61ca3e865ba)

</details>

### 다중 단말 관제와 원격 제어

- **그룹장 PC**　교사 PC에는 클라이언트로, 그룹원 PC에는 서버로 동작하도록 C++/CLI 래퍼 구현
- **중복 해제 방지**　래퍼는 참조만 정리하고 서버와 클라이언트의 메모리는 소유권을 가진 상위 C++ 객체에서만 해제

<details>
<summary><strong>다중 연결 관리와 전체 보기 전환 시 영상 수신 오류</strong></summary>

![전체 보기 전환 시 모니터링 시작 요청을 없애고 그룹 선택만 해제하도록 수정한 전후 비교](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/group-session.png)

*예시 데이터로 재구성한 전체 보기 전환 과정*

- **일반 수업**　교사·학생·리모트용 Windows 프로그램과 학생·리모트용 Android 앱 개발<br>SDK의 UDP 멀티캐스트 기반 단말 탐색과 TCP/IP 연결 기능을 연동하고 재접속 시 학생 번호로 연결 ID 갱신
- **그룹 수업**　교사·그룹장·그룹원·리모트용 Windows 프로그램 개발<br>초기에는 송신자 유형과 선택한 그룹원 ID로 화면을 구분하고, 이후 교사와 그룹원의 영상 수신 콜백을 분리해 `Dispatcher`에서 화면 갱신
- **제어 대상 전환**　이전 대상의 이벤트 구독 해제 후 입력 전달 객체 교체
- **전체 보기 전환 오류**　특정 그룹에서 전체 보기로 돌아올 때 학생 화면이 사라지는 조건을 네이티브 담당자와 공유하고 요청·수신 순서 대조
  - **직접 수정**　WPF에서 이미 진행 중인 모니터링을 다시 시작하던 중복 요청 제거
  - **네이티브 담당자**　SDK 상태 전환 중 영상 수신이 중단되는 문제 수정

[Notion에서 그룹별 연결 구조와 제어 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb635268074931ada3dc1d3fdde)

</details>

<details>
<summary><strong>Windows 네트워크 장치 제어와 다중 모니터 잠금</strong></summary>

- **권한 분리**　WMI로 물리 어댑터를 조회하고 관리자 권한이 필요한 장치 제어는 별도 프로세스에서 실행
- **동시 변경 방지**　전역 Named Mutex로 여러 프로세스의 동시 변경을 막고, 대체할 활성 어댑터가 없으면 마지막 연결 해제 요청 차단
- **통신 경로**　유·무선 동시 연결 시 PowerShell로 IPv4 인터페이스와 기본 경로의 메트릭을 조정해 유선 연결 우선
- **다중 모니터 잠금**　WebView2 키오스크가 잠금 창을 가리지 않도록 최상위 표시와 자동 활성화 제어<br>모니터 구성 변경 시 Rx.NET의 `Throttle`로 연속 이벤트를 모아 모니터별 잠금 창 재생성

</details>

### 음성 인식·번역 공통 DLL과 사용량 집계

- **gRPC 스트림 전환**　자막이 끊기지 않도록 기존 연결을 유지한 채 새 인식기에 첫 오디오를 보낸 뒤 전환
- **사용량 중복 집계 방지**　PHP·MySQL 서버에서 공용 계정 행을 잠근 뒤 PC별 사용 시간과 번역 글자 수의 증가분만 합산<br>계정 총사용량과 PC별 기준값을 한 트랜잭션에서 갱신

<details>
<summary><strong>음성 입력 동기화, 중복 번역 방지와 Direct2D 자막 처리</strong></summary>

- **공통 DLL**　일반·그룹 수업용 .NET Standard 2.0 라이브러리에 Google Speech-to-Text의 gRPC 양방향 스트리밍과 Translation v2 REST API 연동
- **인식기 전환**　DLL의 기본 스트림 시간을 300초로 설정하고 종료 15초 전부터 다음 인식기 준비
- **입력 동기화**　오디오 버퍼 두 개를 번갈아 쓰고 입력과 버퍼 교체에 같은 잠금 적용. 입력이 비면 10ms 길이의 무음 PCM 전송
- **재시작 제어**　`SemaphoreSlim`으로 재시작 요청을 하나씩 처리하고, 대기 중 사용자가 인식을 끝냈을 수 있어 잠금 획득 후 종료·취소 상태 재확인
- **번역 요청**　중간 인식 결과는 이전 문장과 겹치지 않는 부분만 번역하고 문장 확정 시 전체 번역<br>종료 시에는 직전 확정 문장과 다른 미처리 문장만 추가 요청
- **자막 렌더링**　WPF 자막 컨트롤에서 Direct2D 렌더링과 출력 대상 재생성에 같은 잠금 적용<br>`Unloaded`에서 출력 대상을 분리한 뒤 비트맵과 텍스처 해제

[Notion에서 인식기 전환과 자막 처리 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680ad8a7eddbab0a4c1ab)

</details>

<details>
<summary><strong>PHP·MySQL 동시 요청과 재로그인 처리</strong></summary>

- **중복·지연 요청**　같은 요청이 반복되거나 과거 누적값이 늦게 도착해도 PC별 기준값 유지
- **재로그인**　이미 집계한 번역 글자 수가 다시 더해지는 오류 수정
- **데이터 정합성**　계정별 총사용량, PC별 기준값, 사용 이력을 한 트랜잭션에서 갱신하고 오류 발생 시 전체 롤백

[Notion에서 사용량 집계 방식 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680a689e1ef398297be1e)

</details>

### FFmpeg 강의 녹화와 실시간 송출

- **녹화·송출 동시 실행**　인코더를 분리해 한쪽을 중단해도 다른 쪽의 화면과 오디오 캡처 유지
- **오디오 리샘플링**　출력 버퍼 주소 대신 샘플 수를 전달하던 오류 수정. 용량이 부족할 때만 버퍼 재할당

<details>
<summary><strong>인코딩 형식, 녹화 첫 화면과 PCM 버퍼 계산</strong></summary>

- **녹화·송출**　영상은 H.264, 오디오는 AAC로 인코딩해 MP4로 저장. 실시간 송출 시 RTMP에는 FLV, UDP에는 MPEG-TS 사용
- **녹화 첫 화면**　첫 장면이 검게 저장되는 문제를 줄이기 위해 화면·오디오 캡처와 프레임 타이머의 준비 상태 확인<br>영상 프레임 콜백을 3회 이상 받아야 녹화를 시작하고, 2초 안에 준비 조건을 충족하지 못하면 시작 중단
- **오디오 버퍼**　시스템 오디오를 48kHz 스테레오 16비트 PCM으로 변환하고 C#에서 출력 데이터 주소와 샘플 수를 구분해 전달<br>`채널당 샘플 수 × 채널 수 × 2바이트`로 버퍼 크기를 계산하고 `checked`로 정수 오버플로 검사

</details>

</details>

<details>
<summary><strong>딕스소프트</strong>　CCTV 영상 분석 · 카메라 제어 · 다중 채널 재생</summary>

**연구개발팀 연구원**　·　2022.01 – 2023.01

### CCTV 영상 분석과 번호판 인식

- **번호판 탐지와 OCR**　Python·OpenCV로 영상을 전처리하고 YOLOv5 번호판 탐지 모델을 직접 학습<br>탐지한 영역을 잘라 OCR로 차량 번호를 읽고 카메라 ID, 탐지 시각과 함께 Go 서버에 전송
- **GoCV 움직임 감지**　연속된 세 프레임에서 얻은 두 차영상을 이진화하고 비트 AND 연산으로 공통 변화 영역 추출
- **무단횡단 판정**　횡단보도를 탐지해 분석 영역에서 제외하고 차도 내 보행자의 이동 경로를 추적해 횡단 여부 판정

<details>
<summary><strong>불법 주정차 탐지용 관심 영역(ROI) 관리와 gRPC 이미지 전송</strong></summary>

- **프레임 비교**　세 프레임을 회색조로 바꾼 뒤 가운데 프레임을 앞뒤 프레임과 각각 비교<br>두 차영상에서 공통으로 바뀐 픽셀을 찾고 모폴로지 열기 연산으로 작은 잡음 제거
- **감지 결과**　움직임이 감도별 기준 횟수를 넘으면 해당 장면을 저장하고 감지 시각과 카메라 정보 전송
- **카메라별 ROI**　관제 화면에서 사각형과 다각형을 그려 카메라별 분석 영역 지정
- **불법 주정차 ROI**　탐지용 다각형 좌표를 저장하고 영상 입력 정보와 함께 분석 프로그램에 전달하도록 Protobuf 메시지와 Go 서버 확장
- **gRPC 클라이언트 스트리밍**　Go 분석 서버에서 관리 서버로 탐지 정보를 먼저 전송<br>차량과 번호판 이미지를 별도 Protobuf 메시지로 구분하고 각 이미지를 일정 크기로 나눠 전송

[Notion에서 영상 분석과 관제 연동 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526808196e4ee116fd4e71a)

</details>

### PTZ 카메라 제어와 장비 관리

- **대각선 이동**　조이스틱 한 축이 범위를 벗어나면 이동 명령이 누락되는 오류 수정<br>WPF에서 두 축의 좌표를 각각 보정한 뒤 수평·수직 속도를 한 번의 gRPC 요청으로 전송
- **줌 속도 제어**　C# 클라이언트와 Go 서버의 `.proto` 파일을 직접 작성하고 PTZ 메시지에 줌 속도 필드 추가<br>관리 서버에서 전달한 방향과 속도를 녹화 서버에서 ONVIF 제어값으로 변환

<details>
<summary><strong>조이스틱 제어 화면과 Go·MySQL 장비 설정</strong></summary>

![가상 CCTV 관제 화면에서 조이스틱 위치로 카메라의 수평·수직 이동 속도를 조절하는 장면](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/ptz-joystick.png)

*예시 데이터로 재구성한 PTZ 카메라 제어 화면*

- **조이스틱 입력**　WPF Canvas의 좌표를 축별로 −1에서 1 사이의 속도 값으로 변환<br>마우스 버튼을 놓으면 정지 명령을 전송하고 휠로 줌과 초점 조절
- **장비 설정**　Protobuf에 장비 보안등급을 추가하고 MySQL 테이블과 쿼리 확장<br>`sqlc`로 생성한 Go 함수로 보안등급과 녹화 보관 기간 저장
- **접근 권한**　상위 그룹에서 상속한 권한은 유지하고 장비에 직접 부여한 권한만 삭제할 수 있도록 구현

[카메라 줌 속도 전달 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/camera-control.png)　·　[Notion에서 PTZ 제어 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb635268056b40cca3a2f5433ba)

</details>

### 다중 카메라 녹화 영상 조회와 타임라인 재생

- **미리보기 시각 불일치**　조회 시각을 한 번만 계산해 여러 카메라의 미리보기 시각 통일
- **영상 주소 갱신**　LibVLCSharp 재생 종료 시 주소 재요청, 버퍼링 또는 재생 시작 시 요청 중단

<details>
<summary><strong>WPF 타임라인 좌표 계산과 LibVLCSharp 재생 제어</strong></summary>

![30초 이동 후 카메라 네 대의 미리보기와 WPF 타임라인이 같은 조회 시각을 표시하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/recording-timeline.png)

*예시 데이터로 재구성한 카메라별 미리보기와 녹화 타임라인*

- **원인과 수정**　카메라별 미리보기 요청마다 기준 시각이 바뀌는 문제를 찾아 시각 계산을 반복문 밖으로 이동
- **타임라인**　전체 너비에서 선택 위치가 차지하는 비율을 구하고 확대·축소 단계에 맞춰 보정해 녹화 시각 계산<br>영상 분석 결과의 탐지 시각을 이벤트 마커로 표시
- **녹화 영상 조회**　녹화 시각을 Protobuf `Timestamp`에 담아 카메라 ID와 함께 gRPC로 전송하고 서버에서 받은 주소로 영상 재생
- **재생 제어**　LibVLCSharp의 `StateChanged` 이벤트를 WPF `Dispatcher`에서 처리<br>`Ended`에서 주소 재요청 타이머를 시작하고 `Buffering` 또는 `Playing`에서 중지

[Notion에서 카메라별 조회 시각 비교하기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526802e99d7ebcc04007231)

</details>

</details>

<details>
<summary><strong>AI 활용과 검증</strong>　설계 검토 · 실기기 회귀 시험 · 릴리스 관리</summary>

- **ChatGPT**　기획 단계부터 요구사항과 코드를 나눠 설명하며 그룹장 PC의 연결 구조와 음성 인식기 전환 조건 검토<br>직접 만든 WPF 시험 앱의 JSON 로그에서 인식기 전환 전후의 자막과 번역문 대조
- **Codex**　JNI 버퍼 전달과 C++ 송출 중지 경로를 추적해 두 스레드의 실행 순서를 SDK 구현과 대조<br>Codex와 함께 작성한 C++ 회귀 테스트를 갤럭시탭에서 실행해 프레임 처리 중 중지 요청이 대기하는지 확인
- **릴리스 관리**　PHP 서버 작업 범위와 승인 기준을 `AGENTS.md`에 정리<br>Codex와 함께 릴리스용 Skill을 만들어 변경 내역과 릴리스 노트 검토

[Notion에서 개발·검증 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb6352680418049db564940f0f2)

</details>

<details>
<summary><strong>기술 스택</strong>　Windows · 네이티브·영상 · 모바일 · 서버·통신 · 영상 분석</summary>

| 분야 | 주요 기술 |
|---|---|
| **Windows** | C# · .NET 8 · WPF · MVVM |
| **네이티브·영상** | C++ · C++/CLI · FFmpeg · Direct3D 11 |
| **모바일** | Android · Java · JNI |
| **서버·통신** | Go · gRPC · Protobuf · MySQL · RTSP |
| **영상 분석** | Python · OpenCV · ONNX Runtime · OCR |

</details>
