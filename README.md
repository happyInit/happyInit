### 김봉수 · Bongsu Kim

SOLAPI에서 메시징 서비스의 인프라를 맡고 있는 DevOps 엔지니어입니다.
서비스가 멈추지 않게 바꾸는 일, 장애의 원인을 없애는 일, AI 에이전트와 함께 일하는 방식을 만드는 일에 시간을 씁니다.

DevOps Engineer at SOLAPI. I keep a messaging platform running while it changes, and I build Royal, a desktop app for working with AI agents.

#### 지금 만드는 것

**[Royal](https://github.com/happyInit/royal)** · 여러 AI 에이전트에 일을 맡기고, 결정은 사람이 단계마다 내리는 데스크톱 앱

- 일을 단계로 나누고 중요도만큼만 묻습니다. 단계 순서 같은 규칙은 AI의 기억이 아니라 프로그램이 지킵니다.
- 레포 사이의 관계를 읽어 지도로 만들고, 선마다 근거(파일과 줄)를 남깁니다. 에이전트는 무엇을 바꾸기 전에 지도에 묻습니다.
- 새 장치는 넣기 전에 잽니다. 같은 물음을 조건 하나만 바꿔 다시 풀려 견주고, 값을 못 하면 뺍니다.

TypeScript · Electron · MIT

#### 일하는 방식

- **무중단이 먼저입니다.** 바꾸기 전에 적용되는 길과 되돌리는 법부터 확인하고, 단계마다 검증하며 넓힙니다.
- **증상이 아니라 원인을 고칩니다.** 이번 한 건에서 멈추지 않고, 같은 종류의 문제가 다시 생기지 않게 도구와 기본값을 고칩니다.
- **잰 것으로 정합니다.** 숫자는 서로 다른 두 방법으로 세고, 추정은 추정이라고 적습니다.

Kubernetes · GitOps · Terraform · AWS · 관측 · 비용

#### 이전 프로젝트

**[밀플래닝](https://github.com/happyInit/food-budget-app)** · 월 식비 예산으로 한 달 식단과 장보기를 짜 주는 서비스 · 2026 · 5명 · 인프라 리드 · 더존비즈온 최우수상 · [app.mealbong.cloud](https://app.mealbong.cloud)

- 물리 서버 3대에 온프레미스 Kubernetes를 올리고, 같은 구성을 AWS EKS로 옮겼습니다.
- 카나리 배포와 자동 분석 · 롤백: [Rollout](https://github.com/happyInit/mealplanning-config/blob/main/services/account/base/rollout.yaml) · [AnalysisTemplate](https://github.com/happyInit/mealplanning-config/blob/main/services/account/base/analysistemplate.yaml)
- EKS 인프라 Terraform(VPC · EKS · Karpenter · ALB · WAF): [infra/terraform/aws-platform](https://github.com/happyInit/food-budget-app/tree/main/infra/terraform/aws-platform)
- 배포 매니페스트(ArgoCD): [mealplanning-config](https://github.com/happyInit/mealplanning-config)

팀 프로젝트라 팀원 작업도 함께 들어 있습니다. 제가 맡은 부분은 [bongsu.cloud](https://bongsu.cloud)에 정리했습니다.

#### 그 밖에

- CKA (2026.09)
- 프론트엔드 개발을 2년 하다가 인프라로 옮겼습니다.
