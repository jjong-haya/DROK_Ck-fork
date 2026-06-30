# drokck

ROS 2 기반의 CAN 통신 및 조이스틱 입력 제어 패키지입니다.

이 패키지는 RMD 모터 제어와 관련된 기본 노드 구성을 포함하며, YAML 설정 파일을 통해 스레드 및 CAN 인터페이스를 구성할 수 있습니다.

## 주요 기능

- ROS 2 C++ 노드 기반 실행
- 조이스틱 입력 수신 및 제어 로직 처리
- CAN 인터페이스 초기화 및 모터 상태 처리
- 스레드 설정과 CAN 설정을 YAML로 관리
- 모터 상태(온도, 토크, 속도, 각도) 토픽 발행

## 디렉터리 구조

- `src/` : 메인 노드와 제어 관련 소스 코드
- `include/` : 헤더 파일
- `config/` : 설정 파일
- `logs/` : 실행 로그 저장 위치

## 요구사항

- ROS 2
- CMake
- ament_cmake
- yaml-cpp
- ament_index_cpp

## 빌드

```bash
source /opt/ros/<distro>/setup.bash
cd ~/ros2_ws/src
git clone https://github.com/leeyunjae66/DROK_Ck.git
cd ..
colcon build --packages-select drokck
source install/setup.bash
```

## 실행

```bash
ros2 run drokck drokck
```

조이스틱 입력을 사용하려면 적절한 조이스틱 노드를 실행하고, 토픽 이름이 `joy_vehicle`로 전달되도록 설정하면 됩니다.

## 설정

기본 설정 파일은 다음 경로에 있습니다.

- `config/core_config.yaml`

이 파일에서 다음 항목을 수정할 수 있습니다.

- 스레드 코어/정책/우선순위
- CAN 인터페이스 이름 및 ID

## 참고

이 저장소는 ROS 2 환경에서 CAN 기반 제어 시스템을 실험하거나 테스트하는 데 사용하기 위한 예제/기본 패키지입니다.
