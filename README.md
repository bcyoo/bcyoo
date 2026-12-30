# 실시간 영상 처리와 장비 제어

**CCTV 영상 관제 시스템과 교육용 원격 제어 프로그램을 개발해 온 소프트웨어 개발자입니다.**

- **화면 공유와 원격 제어**　C#·WPF 프로그램과 Android 앱에 C++ SDK를 연동해 여러 단말을 원격 제어했습니다.
- **CCTV 영상 분석과 관제**　YOLOv5로 찾은 번호판을 OCR로 읽고, 탐지 시각과 해당 카메라의 녹화 영상을 연결했습니다.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logoColor=white)

[**Notion 포트폴리오 ↗**](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)

## 보은전자방송통신

**기술개발연구소 주임연구원**　·　2023.05 – 현재

일반 수업용 Windows 프로그램 3종과 Android 앱 2종에서 교사와 학생 간 양방향 화면 공유를 구현했습니다.<br>
그룹 수업용 Windows 프로그램 4종은 C#·.NET 8·WPF(MVVM)로 개발했습니다.<br>
현재는 제품 개발과 릴리스 관리, 학교 현장의 네트워크 장애 대응을 맡고 있습니다.

### Windows·Android 화면 공유와 네이티브 메모리 관리

- **Android 13 화면 밀림**　일부 태블릿에서 영상의 각 행 끝에 붙은 패딩을 다음 줄의 픽셀로 읽었습니다.<br>패딩이 있을 때만 유효한 픽셀을 재사용 버퍼에 복사해 화면 밀림을 해결했습니다.
- **JNI 메모리 누수**　송출 재개 시 기존 버퍼를 해제하지 않고 포인터를 덮어쓰는 문제를 찾았습니다.<br>별도 개발 브랜치에서 `std::unique_ptr`로 버퍼를 관리하고 마지막 프레임 처리가 끝난 뒤 버퍼를 해제했습니다.
- **실기기 검증**　교사 PC와 갤럭시탭을 연결한 시험에서 **버퍼 11개가 각각 한 번씩 해제**된 것을 앱 로그로 확인했습니다.

<details>
<summary><strong>화면 캡처와 JPEG 전송, WPF·OpenGL ES 부분 갱신</strong></summary>

![SDK에서 변경 영역을 JPEG로 전송하고 교사 PC에서 좌표와 행 간격에 맞춰 해당 영역만 복사하는 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/screen-sharing.png)

*실제 동작을 예시 데이터로 재구성한 그림입니다.*

- **캡처**　Windows에서는 C++/CLI로 Direct3D 11·DXGI 캡처 모듈을 연동했습니다. DXGI 초기화에 실패하면 모듈이 GDI로 전환합니다. Android에서는 MediaProjection과 VirtualDisplay로 캡처한 프레임을 ImageReader에서 받아 JNI로 전달했습니다.
- **JNI 버퍼 검사**　`RowStride`가 `PixelStride`의 배수여도 행 끝에 패딩이 있을 수 있었습니다. 색상 변환이 필요 없는 4바이트 픽셀은 `RowStride`가 `화면 너비 × 4바이트`와 일치할 때만 원본 버퍼를 사용했습니다.
- **전송**　공통 C++ SDK는 이전 프레임과 비교해 변경 영역을 찾습니다. 변경 면적에 따라 해당 영역이나 전체 화면을 JPEG로 압축해 전송합니다.
- **WPF**　`Dispatcher`로 UI 스레드에 갱신을 요청하고 `WriteableBitmap`을 잠갔습니다. 변경 좌표와 두 버퍼의 행 간격을 적용해 바뀐 픽셀만 한 줄씩 복사했습니다. `WriteableBitmap.AddDirtyRect`로 갱신 범위를 지정했습니다.
- **OpenGL ES**　JNI의 `DirectByteBuffer`로 받은 변경분을 `glTexSubImage2D`로 반영했습니다. 첫 전체 프레임이 도착한 뒤부터 순번을 확인해 변경분을 누적하고, Surface가 다시 생성되면 마지막 화면을 복원했습니다.

[Notion에서 화면 밀림 원인과 렌더링 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb6352680c29654d56775df68a3)

</details>

<details>
<summary><strong>JNI 버퍼 소유권과 프레임 처리 중 송출 중지 시험</strong></summary>

- ADB로 PSS와 네이티브 힙 사용량을 측정하고 버퍼별 생성·해제 기록을 대조했습니다. 송출 중지 시 SDK는 버퍼 참조만 끊고 실제 메모리는 앱에서 해제해야 하는 구조였습니다.
- 프레임 처리 객체에 RAII를 적용하고 프레임 처리와 송출 중지에 같은 `std::mutex`를 사용했습니다. SDK에서 버퍼를 분리하는 중 예외가 발생하면 앱이 소유권을 유지하도록 했습니다.
- 갤럭시탭에서 SDK 동작을 모사한 C++ 시험을 진행했습니다. 송출 시작·중지 5회와 화면 회전, 대상 전환 과정에서 생성한 버퍼 9개가 모두 해제됐습니다. 프레임 처리 도중 들어온 중지 요청이 처리 완료까지 대기하는 것도 확인했습니다.

[Notion에서 스레드별 처리 순서와 시험 결과 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb635268061a666f61ca3e865ba)

</details>

### 다중 단말 관제와 원격 제어

- **그룹장 PC**　교사 PC에는 클라이언트로, 그룹원 PC에는 서버로 동작하도록 C++/CLI 래퍼를 구현했습니다.
- **중복 해제 방지**　래퍼는 참조만 정리하고 서버와 클라이언트를 소유한 상위 C++ 객체만 메모리를 해제하도록 수정했습니다.

<details>
<summary><strong>다중 연결 관리와 전체 보기 전환 시 영상 수신 오류</strong></summary>

![전체 보기 전환 시 모니터링 시작 요청을 없애고 그룹 선택만 해제하도록 수정한 전후 비교](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/group-session.png)

*실제 동작을 예시 데이터로 재구성한 그림입니다.*

- 일반 수업용 Windows 프로그램(교사·학생·리모트)과 Android 앱(학생·리모트)을 개발했습니다. SDK의 UDP 멀티캐스트 기반 단말 탐색과 TCP/IP 연결 기능을 연동했습니다. 재접속 시 학생 번호를 기준으로 연결 ID를 갱신했습니다.
- 그룹 수업용 교사·그룹장·그룹원·리모트 프로그램을 개발했습니다. 초기에는 송신자 유형과 선택한 그룹원 ID로 화면을 구분했습니다. 이후 교사와 그룹원의 영상 수신 콜백을 분리해 `Dispatcher`에서 화면을 갱신했습니다. 제어 대상이 바뀌면 기존 이벤트 구독을 해제하고 입력 전달 객체를 교체했습니다.
- 특정 그룹을 보다가 전체 보기로 돌아오면 학생 화면이 사라졌습니다. 네이티브 담당자와 재현 조건을 공유하고 요청과 수신 순서를 대조했습니다. 저는 WPF에서 모니터링을 다시 시작하던 중복 요청을 제거했고, 동료는 SDK에서 영상 수신이 중단되는 문제를 수정했습니다.

[Notion에서 그룹별 연결 구조와 제어 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb635268074931ada3dc1d3fdde)

</details>

<details>
<summary><strong>Windows 네트워크 장치 제어와 다중 모니터 잠금</strong></summary>

- WMI로 물리 어댑터를 조회하고 관리자 권한이 필요한 장치 제어를 별도 프로세스로 분리했습니다. 전역 Named Mutex로 프로세스 간 동시 변경을 막고, 다른 활성 어댑터가 없으면 마지막 연결을 끊지 않도록 했습니다.
- 유선과 무선이 동시에 연결되면 PowerShell로 IPv4 인터페이스와 기본 경로의 메트릭을 조정해 유선 연결을 우선했습니다.
- WebView2 키오스크가 잠금 창을 가리지 않도록 최상위 표시와 자동 활성화를 제어했습니다. 모니터 구성이 바뀔 때는 Rx.NET의 `Throttle`로 연속 이벤트를 모아 화면별로 잠금 창을 다시 만들었습니다.

</details>

### 음성 인식·번역 공통 DLL과 사용량 집계

- **gRPC 스트림 전환**　자막이 끊기지 않도록 기존 연결을 유지한 채 새 인식기에 첫 오디오를 보낸 뒤 전환했습니다.
- **공용 계정의 중복 집계 방지**　PHP 서버에서 여러 PC의 사용량을 처리할 때 MySQL 트랜잭션으로 계정 행을 잠갔습니다.<br>PC별 사용 시간과 번역 글자 수의 증가분만 합산하고 계정 총사용량과 PC별 기준값을 한 트랜잭션에서 갱신했습니다.

<details>
<summary><strong>음성 입력 동기화, 중복 번역 방지와 Direct2D 자막 처리</strong></summary>

- 두 제품이 함께 쓰는 .NET Standard 2.0 DLL에 Google Speech-to-Text의 gRPC 양방향 스트리밍과 Translation v2 REST API를 연동했습니다. DLL에서 스트림 유지 시간을 기본 300초로 설정하고 종료 15초 전부터 다음 인식기를 준비했습니다.
- 오디오 버퍼 두 개를 번갈아 쓰고, 입력과 버퍼 교체에 같은 잠금을 적용했습니다. 입력이 잠시 비면 10ms 길이의 무음 PCM을 전송했습니다.
- `SemaphoreSlim`으로 인식기 재시작을 한 번에 하나씩 처리했습니다. 대기 중 사용자가 인식을 끝낼 수 있어 잠금을 얻은 뒤에도 종료·취소 상태를 확인했습니다.
- 중간 인식 결과는 이전 문장과 겹치는 구간을 제외하고 새로 들어온 부분만 번역했습니다. 문장이 확정되면 전체를 번역하고, 종료 시에는 직전 확정 문장과 다른 미처리 문장만 추가로 요청했습니다.
- WPF 자막 컨트롤에서 Direct2D 렌더링과 출력 대상 재생성에 같은 잠금을 적용했습니다. `Unloaded`에서 출력 대상을 분리한 뒤 비트맵과 텍스처를 해제했습니다.

[Notion에서 인식기 전환과 자막 처리 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680ad8a7eddbab0a4c1ab)

</details>

<details>
<summary><strong>PHP·MySQL 동시 요청과 재로그인 처리</strong></summary>

- 같은 요청이 반복되거나 과거 누적값이 늦게 도착해도 PC별 기준값을 유지했습니다. 재로그인 시 이미 집계한 번역 글자 수가 다시 더해지는 문제도 수정했습니다.
- 계정별 총사용량과 PC별 기준값을 갱신할 때 사용 이력도 같은 트랜잭션에 기록했습니다. 어느 단계에서든 오류가 발생하면 전체 변경을 롤백했습니다.

[Notion에서 사용량 집계 방식 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4469feb6352680a689e1ef398297be1e)

</details>

### FFmpeg 강의 녹화와 실시간 송출

- **인코더 분리**　녹화와 송출에 별도 인코더를 사용해 한쪽을 중단해도 다른 쪽의 화면과 오디오 캡처를 유지했습니다.
- **오디오 리샘플링**　출력 버퍼 주소 대신 샘플 수를 넘기던 오류를 고치고, 용량이 부족할 때만 버퍼를 재할당했습니다.

<details>
<summary><strong>인코딩 형식, 녹화 첫 화면과 PCM 버퍼 계산</strong></summary>

- 영상은 H.264, 오디오는 AAC로 인코딩해 MP4로 저장했습니다. 실시간 송출은 RTMP에 FLV, UDP에 MPEG-TS를 사용했습니다.
- 첫 장면이 검게 저장되는 문제를 줄이기 위해 화면·오디오 캡처와 프레임 타이머가 준비되고 영상 프레임 콜백이 3회 이상 들어온 뒤 녹화를 시작했습니다. 2초 안에 조건이 충족되지 않으면 시작을 중단했습니다.
- 시스템 오디오를 48kHz 스테레오 16비트 PCM으로 변환했습니다. C#에서 출력 데이터 주소와 샘플 수를 구분해 전달했습니다. `채널당 샘플 수 × 채널 수 × 2바이트`로 버퍼 크기를 계산하고 `checked`로 정수 오버플로를 검사했습니다.

</details>

## 딕스소프트

**연구개발팀 연구원**　·　2022.01 – 2023.01

### CCTV 영상 분석과 번호판 인식

- **번호판 탐지와 OCR**　Python·OpenCV로 영상을 전처리하고 YOLOv5 번호판 탐지 모델을 직접 학습했습니다.<br>탐지한 영역을 잘라 OCR로 차량 번호를 읽고, 카메라 ID와 탐지 시각을 함께 Go 서버에 보냈습니다.
- **움직임 감지**　GoCV로 연속된 세 프레임을 비교해 두 차영상을 구한 뒤, 이진화와 비트 AND 연산으로 움직임을 찾았습니다.
- **무단횡단 판정**　횡단보도를 탐지한 뒤 그 밖의 차도에서 보행자의 이동 경로를 추적해 도로를 가로질렀는지 판정했습니다.

<details>
<summary><strong>불법 주정차 탐지용 관심 영역(ROI) 관리와 gRPC 이미지 전송</strong></summary>

- 연속된 세 프레임을 회색조로 바꾼 뒤 가운데 프레임을 앞뒤 프레임과 비교했습니다. 두 차영상에서 공통으로 바뀐 픽셀을 찾고 모폴로지 열기 연산으로 작은 잡음을 제거했습니다. 움직임이 감도별 기준 횟수를 넘으면 장면을 저장하고 감지 시각과 카메라 정보를 보냈습니다.
- 관제 화면에서 카메라별로 사각형과 다각형을 그려 분석 영역을 지정하도록 구현했습니다. 불법 주정차 탐지용 다각형 좌표를 저장하고 영상 입력 정보와 함께 분석 프로그램으로 보내도록 Protobuf 메시지와 Go 서버를 확장했습니다.
- Go 분석 서버에서 관리 서버로 탐지 정보를 먼저 전송했습니다. 차량과 번호판 이미지는 별도 Protobuf 메시지로 구분하고, 각 이미지를 일정 크기로 나눠 gRPC 클라이언트 스트리밍으로 보냈습니다.

[Notion에서 영상 분석과 관제 연동 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526808196e4ee116fd4e71a)

</details>

### PTZ 카메라 제어와 장비 관리

- **대각선 이동**　조이스틱의 한 축이 범위를 벗어나면 이동 명령이 누락됐습니다.<br>WPF에서 두 축의 좌표를 각각 보정해 수평·수직 속도를 한 번의 gRPC 요청으로 보냈습니다.
- **줌 속도 제어**　C# 클라이언트와 Go 서버의 `.proto` 파일을 직접 작성하고 PTZ 메시지에 줌 속도를 추가했습니다.<br>관리 서버에서 전달한 방향과 속도를 녹화 서버에서 ONVIF 제어값으로 변환했습니다.

<details>
<summary><strong>조이스틱 제어 화면과 Go·MySQL 장비 설정</strong></summary>

![가상 CCTV 관제 화면에서 조이스틱 위치로 카메라의 수평·수직 이동 속도를 조절하는 장면](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/ptz-joystick.png)

*실제 동작을 예시 데이터로 재구성한 그림입니다.*

- WPF Canvas의 좌표를 축별로 −1에서 1 사이의 속도 값으로 변환했습니다. 마우스 버튼을 놓으면 정지 명령을 보내고, 휠로 줌과 초점을 조절하도록 구현했습니다.
- Protobuf에 장비 보안등급을 추가하고 MySQL 테이블과 쿼리를 확장했습니다. `sqlc`로 생성한 Go 함수로 보안등급과 녹화 보관 기간을 저장했습니다.
- 그룹에서 상속한 권한과 장비에 직접 부여한 권한을 구분해 장비 설정 화면에서는 직접 부여한 권한만 삭제할 수 있도록 했습니다.

[카메라 줌 속도 전달 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/camera-control.png)　·　[Notion에서 PTZ 제어 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb635268056b40cca3a2f5433ba)

</details>

### 다중 카메라 녹화 영상 조회와 타임라인 재생

- **조회 시각 불일치**　조회 시각을 반복문 밖에서 한 번만 계산해 여러 카메라의 미리보기 시각을 맞췄습니다.
- **영상 주소 갱신**　LibVLCSharp에서 재생이 끝나면 주소를 다시 요청하고 버퍼링이나 재생이 시작되면 멈췄습니다.

<details>
<summary><strong>WPF 타임라인 좌표 계산과 LibVLCSharp 재생 제어</strong></summary>

![30초 이동 후 카메라 네 대의 미리보기와 WPF 타임라인이 같은 조회 시각을 표시하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/recording-timeline.png)

*실제 동작을 예시 데이터로 재구성한 그림입니다.*

- 카메라별로 미리보기를 요청하는 반복문 안에서 매번 기준 시각까지 바뀌고 있었습니다. 타임라인에서 시각을 계산하는 부분을 카메라별 요청과 분리했습니다.
- 타임라인 전체 너비에서 선택 위치가 차지하는 비율을 구하고 확대·축소 단계에 맞춰 보정해 녹화 시각을 계산했습니다. 탐지 시각은 이벤트 마커로 표시했습니다.
- 녹화 시각을 Protobuf `Timestamp`에 담아 카메라 ID와 함께 gRPC로 보냈습니다. 서버가 반환한 주소로 영상을 재생하고, `StateChanged` 이벤트를 WPF `Dispatcher`에서 처리했습니다. `Ended`에서 재요청 타이머를 시작하고 `Buffering` 또는 `Playing`에서 멈췄습니다.

[Notion에서 카메라별 조회 시각 비교하기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb63526802e99d7ebcc04007231)

</details>

## AI 활용과 검증

- **ChatGPT**　기획 단계부터 요구사항과 코드를 나눠 설명하며 그룹장 PC의 연결 구조와 인식기 전환 조건을 검토했습니다.<br>직접 만든 WPF 시험 앱의 JSON 로그에서 인식기 전환 전후의 자막과 번역문을 대조했습니다.
- **Codex**　JNI의 버퍼 전달 경로와 C++의 송출 중지 경로를 추적해 두 스레드의 실행 순서를 SDK 구현과 대조했습니다.<br>Codex와 함께 작성한 C++ 회귀 테스트를 갤럭시탭에서 실행해 프레임 처리 중에 중지 요청이 대기하는지 확인했습니다.
- **릴리스 검토**　PHP 서버의 작업 범위와 승인 기준을 `AGENTS.md`에 정리했습니다.<br>Codex와 함께 릴리스용 Skill을 만들어 변경 내역과 릴리스 노트를 검토했습니다.

[Notion에서 개발·검증 과정 보기 ↗](https://bcyoo.notion.site/C-WPF-Windows-4459feb63526809ba619f9e4ad81d075#4459feb6352680418049db564940f0f2)

## 기술 스택

| 분야 | 주요 기술 |
|---|---|
| **Windows** | C# · .NET 8 · WPF · MVVM |
| **네이티브·모바일** | C++ · C++/CLI · Android · Java · JNI |
| **그래픽·미디어** | Direct2D · Direct3D 11 · OpenGL ES · FFmpeg · LibVLCSharp |
| **통신·장비 제어** | TCP/IP · UDP Multicast · gRPC · Protobuf · ONVIF |
| **서버·데이터베이스** | Go · PHP · MySQL · sqlc |
| **컴퓨터 비전** | Python · OpenCV · GoCV · YOLOv5 · OCR |
