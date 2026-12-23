---
name: k8s-diag
description: dev 네임스페이스의 배포 장애를 조회만으로 진단한다.
argument-hint: "[증상]"
disable-model-invocation: true
allowed-tools:
  - Bash(kubectl config current-context)
  - Bash(kubectl auth whoami)
  - Bash(kubectl get *)
  - Bash(kubectl describe *)
  - Bash(kubectl logs *)
disallowed-tools:
  - Edit
  - Write
  - NotebookEdit
---

증상: $ARGUMENTS

dev 네임스페이스만 진단한다. 원인이 하나라고 가정하지 않는다.

## 시작하기 전
- 컨텍스트가 kind-k8s-lab이고 auth whoami의 계정이 viewer인지 확인한다. 하나라도 다르면 멈추고 알린다.
- kubectl은 get, describe, logs만 사용하고 모든 조회에 -n dev를 붙인다. 다른 접속 파일은 사용하지 않는다.

## 확인 순서
원인을 찾아도 멈추지 않고 5번까지 확인한다.
1. 배포: 저장소의 설정이 Deployment에 적용됐고 새 파드가 준비됐는가. 적용되지 않았다면 이전 버전의 상태이므로 먼저 알린다
2. 파드: STATUS, READY, RESTARTS가 정상인가
3. 이유: Events와 Last State에 무엇이 남았는가. 자원이 부족하면 requests를 적는다
4. 로그: 컨테이너가 시작했다면 무엇을 남겼는가. 재시작했다면 --previous도 본다
5. 요청 경로: Service의 selector 전체와 파드의 라벨, targetPort와 컨테이너의 포트, EndpointSlice의 주소, 준비 상태, PORTS가 맞는가. 모두 맞으면 Gateway와 정책을 확인할 것으로 적는다

## 답의 형식
- 표: 순서, 정상 또는 이상, 근거가 된 출력 한 줄
- 원인: 조회한 출력으로 확인한 것만 적는다. 하나마다 저장소의 파일과 줄, 고칠 값
- 고치는 순서: 원인마다 커밋을 나눈다. 하나를 고친 뒤 남을 증상과, 1번부터 다시 확인할 것을 적는다
- 확인하지 못한 것: 권한이나 자료가 없어 판단하지 못한 항목

클러스터와 파일은 바꾸지 않는다. 고칠 내용은 제안만 한다.
