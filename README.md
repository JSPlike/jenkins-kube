# jenkins-kube

## Kubernetes 사전준비


### mac

```
# minikube 설치
brew install minikube

# 클러스터시작
minikube start --driver=docker --memory=4096 --cpus=2

# kubectl 설치 확인
kubectl cluster-info
```

### windows

```
# PowerShell을 관리자 권한으로 실행
# WSL2 활성화
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# 재부팅 후 WSL2를 기본 버전으로 설정
wsl --set-default-version 2

# Chocolatey 설치 (패키지 매니저)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# minikube 설치
choco install minikube

# kubectl 설치
choco install kubernetes-cli

# minikube 시작 (Docker Desktop이 실행 중이어야 함)
minikube start --driver=docker --memory=4096 --cpus=2
```

## 📁 프로젝트 구조

```
k8s-jenkins/
├── environments/
│ ├── local/
│ │ ├── kustomization.yaml
│ │ └── jenkins-storage.yaml
│ ├── dev/
│ │ ├── kustomization.yaml
│ │ └── jenkins-storage.yaml
│ └── prod/
│ ├── kustomization.yaml
│ └── jenkins-storage.yaml
├── base/
│ ├── jenkins-deployment.yaml
│ ├── jenkins-service.yaml
│ ├── jenkins-rbac.yaml
│ └── kustomization.yaml
└── README.md
```

## 배포 명령어

```
kubectl apply -k ./base

kubectl apply -k ./environments/local
```

## 서비스 상태확인

```
minikube service list
```





