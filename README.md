# docker-ros-gazebo-test

GitHub Actions로 Docker 이미지를 자동 빌드하여 Docker Hub에 push하는 학습용 레포.

## 이미지

| 이미지 | 베이스 | 용도 |
|---|---|---|
| `skyjung0323/ros-jazzy` | `osrf/ros:jazzy-desktop` | ROS 2 Jazzy desktop만 설치 |
| `skyjung0323/gazebo-harmonic` | `ubuntu:24.04` | Gazebo Harmonic만 설치 |

## 동작 방식

`main` 브랜치에 push하면 [.github/workflows/docker.yml](.github/workflows/docker.yml)이 실행되어
두 Dockerfile을 병렬로 빌드한 뒤 Docker Hub에 push합니다.

필요한 GitHub Secrets:

- `DOCKERHUB_USERNAME` — Docker Hub 사용자명
- `DOCKERHUB_TOKEN` — Docker Hub Personal Access Token (Read/Write 권한)

## 사용 예시

```bash
docker pull skyjung0323/ros-jazzy:latest
docker run --rm -it skyjung0323/ros-jazzy:latest
# 컨테이너 내부에서: ros2 --help
```

```bash
docker pull skyjung0323/gazebo-harmonic:latest
docker run --rm -it skyjung0323/gazebo-harmonic:latest
```

## 수동 트리거

GitHub 레포 → Actions 탭 → "Build and Push Docker Images" → "Run workflow"
