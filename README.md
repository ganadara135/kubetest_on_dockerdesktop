# Windows 10 Pro + WSL2 + Ubuntu 24.04 + Docker Desktop Kubernetes 실습

이 프로젝트는 다음 환경을 전제로 합니다.

- Windows 10 Pro 22H2 (build 19045 권장)
- WSL2
- Ubuntu 24.04 LTS
- Docker Desktop for Windows
- Docker Desktop WSL Integration 활성화
- Docker Desktop Kubernetes 활성화
- 실습 명령은 Ubuntu 24.04 WSL 터미널에서 수행

## 0. 사전 확인

Windows PowerShell:

```powershell
winver
wsl --version
wsl -l -v
```

Ubuntu가 VERSION 2인지 확인합니다.

WSL Ubuntu 24.04:

```bash
cat /etc/os-release
docker version
docker compose version
kubectl config current-context
kubectl get nodes
```

Docker Desktop에서:
- Settings > General > Use the WSL 2 based engine
- Settings > Resources > WSL Integration > Ubuntu-24.04 활성화
- Settings > Kubernetes > Enable Kubernetes

## 1. 첫 실습: 공식 Nginx 이미지 사용

이 실습은 직접 만든 로컬 이미지 때문에 발생하는 `ErrImageNeverPull`을 피하기 위해
공식 `nginx:1.27-alpine` 이미지를 사용합니다.

### 1-1. Namespace 생성

```bash
kubectl apply -f k8s/00-namespace.yaml
```

### 1-2. ConfigMap 생성

```bash
kubectl apply -f k8s/10-configmap.yaml
```

### 1-3. Secret 생성

```bash
kubectl apply -f k8s/15-secret.yaml
```

### 1-4. Deployment 생성

```bash
kubectl apply -f k8s/20-deployment.yaml
```

### 1-5. Service 생성

```bash
kubectl apply -f k8s/30-service.yaml
```

### 1-6. 상태 확인

```bash
kubectl get all -n kube-web
kubectl get pods -n kube-web -o wide
kubectl get configmap -n kube-web
kubectl get secret -n kube-web
```

Pod가 Running/Ready가 될 때까지:

```bash
kubectl get pods -n kube-web -w
```

## 2. 브라우저 테스트

Docker Desktop + WSL2에서는 NodePort보다 port-forward가 안정적입니다.

```bash
kubectl port-forward service/kube-web-service 8080:80 -n kube-web
```

Windows 브라우저:

```text
http://localhost:8080
```

WSL에서도 확인:

```bash
curl -I http://localhost:8080
```

## 3. ConfigMap 변경 테스트

`k8s/10-configmap.yaml`의 문구를 수정한 후:

```bash
kubectl apply -f k8s/10-configmap.yaml
kubectl rollout restart deployment/kube-web -n kube-web
kubectl rollout status deployment/kube-web -n kube-web
```

브라우저 새로고침.

## 4. Secret 확인

샘플 Secret:

```bash
kubectl get secret kube-web-secret -n kube-web -o yaml
```

디코딩:

```bash
kubectl get secret kube-web-secret \
  -n kube-web \
  -o jsonpath='{.data.DEMO_SECRET}' | base64 -d
echo
```

주의:
- 이 Secret은 로컬 실습용입니다.
- 실제 프로젝트에서는 Git에 Secret 원문을 저장하지 않습니다.

## 5. Probe 확인

```bash
kubectl describe deployment kube-web -n kube-web
kubectl describe pod -l app=kube-web -n kube-web
```

Deployment에는:
- readinessProbe
- livenessProbe
- startupProbe
가 설정되어 있습니다.

## 6. Replica 확장

```bash
kubectl scale deployment/kube-web --replicas=3 -n kube-web
kubectl get pods -n kube-web -o wide
```

원복:

```bash
kubectl scale deployment/kube-web --replicas=1 -n kube-web
```

## 7. 로그와 이벤트

```bash
kubectl logs -l app=kube-web -n kube-web
kubectl get events -n kube-web --sort-by=.metadata.creationTimestamp
```

## 8. Service와 Endpoint

```bash
kubectl get service kube-web-service -n kube-web
kubectl get endpoints kube-web-service -n kube-web
```

Endpoint가 `<none>`이면:
- Pod label
- Service selector
를 확인합니다.

```bash
kubectl get pods -n kube-web --show-labels
kubectl get service kube-web-service -n kube-web -o yaml
```

## 9. 선택 실습: 직접 Docker 이미지 빌드

```bash
docker build -t kube-web-custom:1.0 ./custom-image
docker run --rm -p 8081:80 kube-web-custom:1.0
```

브라우저:

```text
http://localhost:8081
```

### Kubernetes 로컬 이미지 사용

환경에 따라 Docker CLI와 Kubernetes 노드의 이미지 저장소가 다를 수 있습니다.
따라서 `imagePullPolicy: Never`에서 `ErrImageNeverPull`이 발생할 수 있습니다.

우선:

```bash
docker images | grep kube-web-custom
```

그 후 선택 YAML:

```bash
kubectl apply -f k8s-optional/40-custom-image-deployment.yaml
```

실패하면 첫 실습(공식 이미지)을 기준으로 Kubernetes 구조를 학습하는 것이 좋습니다.

## 10. 장애 진단 기본 명령

```bash
kubectl get pods -n kube-web
kubectl describe pod -l app=kube-web -n kube-web
kubectl logs -l app=kube-web -n kube-web
kubectl get events -n kube-web --sort-by=.metadata.creationTimestamp
```

대표 상태:
- Pending: 스케줄링 문제
- ErrImagePull / ImagePullBackOff: 이미지 다운로드 문제
- ErrImageNeverPull: Never 정책인데 로컬 이미지 없음
- CrashLoopBackOff: 컨테이너가 반복 종료
- 0/1 Running: Readiness 실패 가능성

## 11. 정리

```bash
kubectl delete namespace kube-web
```

선택 실습 이미지 삭제:

```bash
docker rmi kube-web-custom:1.0
```
