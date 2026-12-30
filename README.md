# C#·WPF Windows 응용 프로그램 개발자

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logoColor=white)
<br>
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logoColor=white)

**C#·WPF 기반의 Windows 응용 프로그램 개발자입니다.**

CCTV 영상 관제 시스템과 교육용 원격 제어 프로그램을 개발해 왔습니다.

Windows와 Android 간 실시간 화면 송수신,<br>
C++ 네이티브 SDK 연동과 영상 버퍼 처리,<br>
네트워크 기반 다중 단말 및 카메라 제어를 담당했습니다.

[**Notion 포트폴리오 ↗**](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)

---

## 경력

**보은전자방송통신**　·　2023.05 – 현재<br>
기술개발연구소 주임연구원

- C#·WPF 및 Android 기반 실시간 화면 공유·원격 제어 프로그램 개발
- C++/CLI·JNI 네이티브 SDK 연동 및 음성 인식·번역 공통 DLL 개발
- 제품 유지보수, 현장 네트워크 장애 대응 및 릴리스 관리

**딕스소프트**　·　2022.01 – 2023.01<br>
연구개발팀 연구원

- C#·WPF 기반 CCTV 관제 프로그램 및 Go·gRPC 서버 개발
- Python 영상 분석, PTZ 카메라 제어 및 녹화 영상 재생 기능 개발

---

## 대표 프로젝트

*아래 그림은 실제 개발 경험을 설명하기 위해 예시 데이터로 재구성했습니다.*

### 01　Windows·Android 실시간 화면 송수신

`C#` `WPF` `C++/CLI` `JNI` `OpenGL ES`

일반 수업에서 사용하는 교사·학생·리모트용 Windows 프로그램 3종과 학생·리모트용 Android 앱 2종을 개발했습니다.

교사는 여러 학생의 화면을 동시에 확인하고 원격으로 제어할 수 있습니다. 교사 화면을 학생들의 Windows PC와 Android 태블릿으로 전송하는 기능도 구현했습니다.

- Windows에서는 C++/CLI로, Android에서는 JNI로 공통 C++ SDK를 연동했습니다.
- SDK가 이전 화면과 비교해 달라진 영역을 JPEG로 압축해 전송하면, 수신 측에서 해당 영역만 갱신했습니다.

![SDK에서 변경 영역을 JPEG로 전송하고 교사 PC에서 좌표와 행 간격에 맞춰 해당 영역만 복사하는 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/screen-sharing.png)

<details>
<summary><strong>영상 버퍼 처리와 플랫폼별 화면 복원</strong></summary>

#### WPF 변경 영역 갱신

- 변경 영역의 좌표와 픽셀 크기를 기준으로 복사할 메모리 위치를 계산했습니다.
- 원본 버퍼와 출력 버퍼의 행 간격을 각각 적용해 필요한 픽셀만 복사하고, `WriteableBitmap.AddDirtyRect`로 갱신 범위를 지정했습니다.

#### Android 캡처 버퍼의 행 간격 처리

- 일부 Android 13 단말에서 전송한 화면이 교사 PC에서 왼쪽으로 밀렸습니다.
- 캡처 버퍼를 비교한 결과, 각 행 끝에 패딩이 있어도 `RowStride`가 `PixelStride`의 배수가 되는 경우가 있었습니다.
- 픽셀 형식과 색상 순서를 확인한 뒤 행 간격이 실제 영상 한 줄의 크기와 일치하면 원본 버퍼를 사용했습니다. 패딩이 있을 때만 유효한 픽셀을 재사용 버퍼로 복사했습니다.

#### OpenGL ES 렌더링과 화면 복원

- 교사 화면을 Android에 표시할 때는 JNI의 `DirectByteBuffer`로 영상 데이터를 받았습니다. OpenGL ES의 `glTexSubImage2D`로 텍스처의 변경 영역만 갱신했습니다.
- 첫 전체 화면이 도착하기 전에는 변경분을 적용하지 않았습니다. 이후에는 프레임 순번을 대조해 이전 데이터를 걸러냈습니다.
- 최초 전체 화면에 이후 변경 영역을 누적하고, Surface가 다시 생성되면 저장한 화면을 복원하도록 구현했습니다.

</details>

---

### 02　다중 단말 관제 및 원격 제어

`C#` `WPF` `C++/CLI` `TCP/IP` `UDP Multicast`

그룹 수업용 교사·그룹장·그룹원·리모트 프로그램 4종을 C#·.NET 8·WPF(MVVM)로 개발했습니다.

그룹장 PC가 교사 PC에는 클라이언트로, 그룹원 PC에는 서버로 동작하도록 C++/CLI 래퍼를 직접 구현했습니다.

- SDK의 UDP 멀티캐스트 기반 단말 탐색과 TCP/IP 연결 기능을 연동했습니다.
- 네이티브 콜백으로 전달받은 단말 상태를 ViewModel에 반영하고, 화면 선택과 원격 제어 요청을 Command로 처리했습니다.

![전체 보기 전환 시 모니터링 시작 요청을 없애고 그룹 선택만 해제하도록 수정한 전후 비교](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/group-session.png)

<details>
<summary><strong>다중 연결과 원격 입력 제어</strong></summary>

#### 영상 송신자 검증

- 교사와 그룹원의 화면을 전환할 때 C++/CLI 콜백에서 영상 송신자 유형과 선택한 그룹원 ID를 대조했습니다.
- 선택한 대상의 영상만 WPF `Dispatcher`를 통해 화면에 반영했습니다.

#### 연결 상태와 제어 권한 관리

- 재접속 시 학생 번호를 기준으로 변경된 연결 ID를 갱신했습니다.
- 제어 대상이 바뀌면 기존 입력 연결과 이벤트 구독을 정리했습니다.
- 키보드·마우스 입력을 전달하기 전에 대상 그룹원의 로그인 상태와 제어 권한을 확인했습니다.

#### 화면 전환 시 영상 수신 오류

- 특정 그룹을 보다가 전체 보기로 돌아오면 학생 화면이 표시되지 않는 문제가 있었습니다.
- 네이티브 담당자와 재현 조건을 공유하고 WPF 프로그램의 요청 순서와 SDK의 영상 수신 상태를 함께 확인했습니다.
- 저는 이미 진행 중인 모니터링을 다시 시작하는 요청을 제거했습니다. 네이티브 담당자는 상태 전환 중 영상 수신이 중단되는 문제를 수정했습니다.

</details>

---

### 03　PTZ 카메라 제어 및 장비 관리

`WPF` `Go` `gRPC` `Protobuf` `ONVIF`

조이스틱을 대각선으로 움직일 때 한 축만 범위를 벗어나도 카메라에 이동 명령이 전달되지 않았습니다.

- 고정된 WPF Canvas에서 두 축의 좌표를 각각 보정해 수평·수직 속도를 한 번의 gRPC 요청으로 보냈습니다.
- 관리 서버와 녹화 서버의 PTZ 메시지에 줌 속도 필드를 추가해 WPF에서 지정한 속도로 카메라를 제어했습니다.

![가상 CCTV 관제 화면에서 조이스틱 위치로 카메라의 수평·수직 이동 속도를 조절하는 장면](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/ptz-joystick.png)

<details>
<summary><strong>조이스틱 좌표 보정과 ONVIF 제어 명령 변환</strong></summary>

#### 이동·줌·초점 제어

- 보정한 좌표를 축별로 −1~1 범위의 이동 속도로 변환했습니다. 마우스 버튼을 놓으면 정지 명령을 보내고, 휠로 줌과 초점을 조절하도록 구현했습니다.
- C# 클라이언트와 Go 서버 간 통신에 쓰는 `.proto` 파일을 직접 작성하고 줌 방향과 속도를 함께 전달하도록 했습니다.
- 관리 서버가 전달한 줌 속도를 녹화 서버에서 확대·축소 방향에 따라 양수 또는 음수로 변환해 ONVIF 명령으로 보냈습니다.

[카메라 줌 속도 전달 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/camera-control.png)

#### 장비 설정과 접근 권한

- Protobuf에 보안등급을 추가하고 MySQL 테이블과 쿼리를 확장했습니다. Go 서버에서는 `sqlc`로 생성한 함수로 보안등급과 녹화 보관 기간을 저장했습니다.
- 상위 그룹에서 상속한 권한과 장비에 직접 부여한 권한을 구분해 장비 설정 화면에서는 직접 부여한 권한만 삭제할 수 있도록 했습니다.

[Notion에서 PTZ 제어 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb635268056b40cca3a2f5433ba)

</details>

---

### 04　다중 카메라 녹화 영상 조회 및 타임라인 재생

`C#` `WPF` `gRPC` `Protobuf` `LibVLCSharp`

여러 카메라의 녹화 영상에서 같은 차량이 지나간 순간을 비교할 수 있도록 WPF 타임라인과 녹화 서버를 연결했습니다.

- 타임라인에서 선택한 위치를 녹화 시각으로 변환해 모든 카메라에 같은 시각의 미리보기를 요청했습니다.
- 영상 주소를 주기적으로 요청하던 방식을 바꿔 LibVLCSharp의 재생 상태에 따라 재요청을 제어했습니다.

![30초 이동 후 카메라 네 대의 미리보기와 WPF 타임라인이 같은 조회 시각을 표시하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/recording-timeline.png)

<details>
<summary><strong>타임라인 좌표 계산과 재생 주소 재요청 조건</strong></summary>

#### WPF 타임라인과 다중 카메라 조회

- WPF Canvas의 전체 너비에 대한 선택 위치의 비율을 구하고, 확대·축소 단계에 따라 보정해 녹화 시각을 계산했습니다. 탐지 시각은 타임라인의 이벤트 마커로 표시했습니다.
- 카메라별 조회를 반복하면서 기준 시각까지 바뀌어 미리보기에 서로 다른 장면이 표시됐습니다. 반복문 밖에서 이동할 시각을 한 번만 계산하도록 수정했습니다.

#### gRPC 조회와 LibVLCSharp 재생 제어

- 녹화 시각을 초 단위 유닉스 시간으로 변환해 Protobuf `Timestamp`에 담았습니다. 카메라 ID와 함께 gRPC로 전송하고, 서버에서 받은 주소로 영상을 재생했습니다.
- LibVLCSharp의 `StateChanged` 이벤트를 WPF `Dispatcher`에서 처리했습니다. `Ended` 상태에서 주소 재요청 타이머를 시작하고, `Buffering` 또는 `Playing` 상태로 바뀌면 멈췄습니다.

</details>

[Notion에서 녹화 시각 불일치 전후 비교 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526802e99d7ebcc04007231)

---

## 심화 개발 경험

<details>
<summary><strong>WPF·Direct2D 렌더링 리소스 관리</strong></summary>

실시간 자막을 WPF와 Direct2D로 표시하는 과정에서 컨트롤의 생명주기에 맞춰 그래픽 리소스를 관리하도록 개선했습니다.

- 화면을 그리는 작업과 렌더링 대상의 생성·해제 작업에 같은 잠금을 적용했습니다.
- 컨트롤의 `Unloaded` 이벤트에서 Direct2D 출력 대상의 연결을 끊고 비트맵과 텍스처를 해제했습니다.
- 컨트롤을 다시 표시할 때는 실제 화면 크기를 확인한 뒤 렌더링 대상을 다시 생성하도록 구성했습니다.

`WPF` · `Direct2D` · `RenderTarget` · `Texture` · `Lock` · `Dispose`

</details>

<details>
<summary><strong>C++ 객체 소유권과 JNI 네이티브 메모리 관리</strong></summary>

#### Windows · C++/CLI 객체 중복 해제 방지

- 상위 C++ 객체가 소유한 서버와 클라이언트를 래퍼 종료자에서도 해제하고 있었습니다.
- 객체 생성과 해제 경로를 추적해 래퍼는 참조만 정리하고 상위 객체가 메모리를 해제하도록 수정했습니다.

#### Android · 영상 송출 중 메모리 누수

- 송출을 멈춰도 네이티브 힙 사용량이 초기 수준으로 돌아오지 않아 ADB 측정값과 버퍼별 생성·해제 기록을 대조했습니다.
- 송출을 재개할 때 이전 버퍼를 해제하지 않고 포인터를 덮어쓰는 코드를 확인해 별도 개발 브랜치에서 버퍼를 `std::unique_ptr`로 관리했습니다.
- 프레임 처리와 송출 중지에 같은 뮤텍스를 적용해 마지막 프레임 처리가 끝나면 SDK의 참조를 끊고 앱에서 버퍼를 해제하도록 했습니다.

#### 갤럭시탭 실기기 검증

| 시험 환경 | 확인 결과 |
|---|---|
| 독립 C++ 모사 시험 | 송출 시작·중지 5회, 화면 회전 및 대상 전환 |
| 모사 시험 버퍼 | 생성한 버퍼 9개 모두 해제 |
| 실제 앱 수업 로그 | 캡처 버퍼 11개가 각각 한 번씩 해제 |

`C++` · `C++/CLI` · `JNI` · `RAII` · `std::unique_ptr` · `Mutex` · `ADB`

</details>

<details>
<summary><strong>gRPC 음성 인식 스트림 전환과 번역 누락 방지</strong></summary>

일반 수업과 그룹 수업에서 함께 쓰는 .NET Standard 2.0 DLL에 Google Speech-to-Text의 gRPC 양방향 스트리밍과 Translation v2 REST API를 연동했습니다.

#### 음성 인식기 전환

- 마이크 입력 중 자막과 번역이 끊기는 문제를 해결하기 위해 새 인식기에 첫 오디오를 보낸 뒤에만 기존 연결에서 새 연결로 전환했습니다.
- 두 오디오 버퍼를 교대로 사용하고 버퍼에 데이터를 쓰는 작업과 버퍼를 교체하는 작업을 동기화했습니다.
- `SemaphoreSlim`으로 중복 재시작을 막고 종료·취소 요청이 들어오면 전환을 중단했습니다.

#### 마지막 문장 번역 누락

- 종료할 때 번역이 빠지지 않도록 남은 인식 결과를 확인하고, 이미 확정한 문장과 다를 때만 마지막 번역을 비동기로 요청했습니다.

`C#` · `.NET Standard` · `gRPC` · `REST API` · `Async/Await` · `SemaphoreSlim`

</details>

<details>
<summary><strong>FFmpeg 오디오 리샘플링과 네이티브 버퍼 처리</strong></summary>

FFmpeg를 연동해 화면과 시스템 오디오를 녹화하고 H.264·AAC 인코딩 및 실시간 송출 기능을 개발했습니다.

#### 오디오 리샘플링 오류

- C#에서 리샘플링 결과를 전달하는 과정에서 출력 버퍼 주소 대신 샘플 수를 전달하던 오류를 수정했습니다.

> **16비트 PCM 버퍼 크기** = 채널당 샘플 수 × 채널 수 × 2바이트

- `checked` 연산으로 정수 오버플로를 검사하고 기존 버퍼의 용량이 부족한 경우에만 새 메모리를 할당했습니다.

#### 녹화 시작 시 검은 화면

- 화면·오디오 캡처와 프레임 타이머의 준비 상태를 확인하고 영상 프레임 콜백을 3회 이상 받은 뒤 녹화를 시작하도록 수정했습니다.
- 2초 안에 준비되지 않으면 녹화 시작을 중단했습니다.

`FFmpeg` · `H.264` · `AAC` · `PCM` · `RTMP` · `UDP`

</details>

<details>
<summary><strong>Windows 네트워크 장치 제어와 프로세스 동기화</strong></summary>

학생 PC의 유·무선 네트워크 어댑터를 조회하고 연결 상태와 통신 경로를 제어하는 기능을 개발했습니다.

- WMI로 물리 네트워크 어댑터를 조회하고 관리자 권한이 필요한 장치 제어 작업을 별도 프로세스로 분리했습니다.
- 여러 프로세스에서 동일한 장치의 상태를 동시에 변경하지 않도록 이름 있는 뮤텍스(Named Mutex)를 적용했습니다.
- 대체할 수 있는 활성 어댑터가 없는 경우 마지막 네트워크 연결을 끊는 요청을 차단했습니다.
- 유선과 무선이 동시에 연결되면 IPv4 인터페이스와 기본 경로의 메트릭을 조정해 유선 통신을 우선하도록 구성했습니다.

`Windows` · `WMI` · `PowerShell` · `Named Mutex` · `IPv4 Routing`

</details>

<details>
<summary><strong>GoCV 움직임 감지와 번호판 인식 결과 전송</strong></summary>

#### 움직임 감지와 관심 영역 설정

- GoCV로 연속된 세 프레임을 회색조로 변환하고 가운데 프레임을 앞뒤 프레임과 각각 비교했습니다. 두 차영상을 이진화한 뒤 비트 AND 연산으로 양쪽에서 모두 변한 픽셀을 찾고, 모폴로지 열기 연산으로 잡음을 줄였습니다.
- 카메라별로 사각형·다각형 관심 영역(ROI)을 지정할 수 있도록 구현했습니다. 횡단보도를 제외한 차도 구간에서 보행자의 이동 경로를 추적해 무단횡단을 판정했습니다.
- 불법 주정차 탐지에 사용하는 다각형 좌표를 관리하도록 Protobuf 메시지와 Go 서버를 확장했습니다.

#### 번호판 탐지·OCR과 gRPC 클라이언트 스트리밍

- Python·OpenCV로 영상을 전처리하고 YOLOv5로 번호판 탐지 모델을 학습했습니다. 탐지한 영역을 잘라 OCR로 차량 번호를 읽고 카메라 ID, 탐지 시각과 함께 Go 분석 서버에 전달했습니다.
- 차량과 번호판 이미지를 별도의 Protobuf 메시지로 구분하고, 이미지를 일정 크기로 나눠 gRPC 클라이언트 스트리밍으로 관리 서버에 전송했습니다.
- WPF 관제 화면에서 차량 번호와 탐지 시각을 선택하면 해당 카메라의 녹화 영상에서 그 장면을 볼 수 있도록 연결했습니다.

[Notion에서 영상 분석과 관제 연동 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526808196e4ee116fd4e71a)

</details>

---

## AI를 활용한 개발과 검증

<details>
<summary><strong>ChatGPT를 활용한 설계와 오류 분석</strong></summary>

그룹 수업 프로그램과 음성 인식·번역 공통 DLL을 기획할 때부터 ChatGPT를 활용했습니다.

- 기능 요구사항과 관련 코드를 나누어 설명하고 그룹장 PC의 서버·클라이언트 구조와 음성 인식기 전환 조건을 검토했습니다.
- 음성 인식이 중단되는 문제를 분석할 때는 마이크 입력부터 gRPC 전송, 인식 결과 수신까지 각 단계의 실행 순서를 확인했습니다.
- 별도의 WPF 시험 프로그램을 개발해 실행 회차, 이벤트 순번, 경과 시간과 인식기 정보를 JSON으로 기록했습니다. 수정 전후의 자막과 번역 결과를 비교해 변경 내용을 검증했습니다.

</details>

<details>
<summary><strong>Codex를 활용한 네이티브 메모리 회귀 시험</strong></summary>

- Codex로 JNI에서 캡처 버퍼를 넘기는 경로와 C++에서 프레임을 처리하고 송출을 중지하는 경로를 나눠 추적했습니다.
- 두 스레드의 실행 순서에 따라 버퍼를 해제할 수 있는 시점을 검토하고 SDK 구현과 직접 대조했습니다.
- SDK 동작을 모사한 C++ 회귀 테스트를 작성해 갤럭시탭에서 실행했습니다. 시험에서는 프레임 처리 중 중지 요청이 대기하는지, 실제 앱 로그에서는 버퍼마다 해제가 한 번씩 기록됐는지 확인했습니다.

</details>

---

## 기술 스택

| 분야 | 기술 |
|---|---|
| **Windows** | C# · .NET 8 · WPF · MVVM |
| **Native & Mobile** | C++ · C++/CLI · Android · Java · JNI |
| **Graphics & Media** | Direct2D · Direct3D 11 · OpenGL ES · FFmpeg |
| **Networking** | TCP/IP · UDP Multicast · gRPC · Protobuf |
| **Backend & Database** | Go · MySQL · sqlc |

[**Notion 포트폴리오 ↗**](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)
