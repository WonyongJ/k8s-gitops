# k8s-practice 작업 규칙

## 이 폴더에서 하는 일
- 이 폴더의 작업은 로컬 kind 클러스터 k8s-lab에서만 한다.
- 모든 kubectl 명령 전에 kubectl config current-context 결과가 kind-k8s-lab인지 확인한다.
- 컨텍스트가 kind-k8s-lab이 아니면 명령을 실행하지 않고 나에게 먼저 알린다.

## 하지 않는 일
- 이름에 prod, production, eks, gke, aks가 들어간 컨텍스트에는 어떤 명령도 실행하지 않는다.
- kubectl delete namespace, kubectl delete pod --all, kubectl delete -f, kubectl drain은 실행 전에 무엇이 지워지는지 먼저 보여 주고 내 확인을 받는다.
- 클러스터 밖의 kubeconfig 파일이나 다른 사람의 클러스터를 건드리지 않는다.
- 내가 주지 않은 이름, 이미지 태그, 버전을 만들지 않는다. 모르는 값은 [확인 필요]로 남긴다.

## YAML을 고칠 때
- 파일을 저장하기 전에 바뀔 내용을 diff로 먼저 보여 준다.
- 적용은 kubectl diff로 차이를 확인한 뒤 kubectl apply로 한다.
- 적용 결과는 kubectl get으로 다시 읽어 확인한다.

## 일을 마친 뒤
- 실행한 명령, 바뀐 리소스, 내가 확인할 것을 세 줄로 알린다.
- 실패한 명령이 있으면 오류 문장과 다음에 볼 것을 함께 적는다.
