<div align="center">

# idea-gongbang

**아이디어 공방** · 남는 맥북 한 대를 서버 삼아, 아이디어를 앱으로 만드는 공간

![launched](https://img.shields.io/badge/launched-0%20%2F%2010-2ea44f?style=flat-square)
![server](https://img.shields.io/badge/server-MacBook-000000?style=flat-square&logo=apple&logoColor=white)
![kubernetes](https://img.shields.io/badge/orchestration-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![cloudflare](https://img.shields.io/badge/ingress-Cloudflare%20Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)

[Mission](#mission) · [Apps](#apps) · [Infrastructure](#infrastructure) · [Server Map](#server-map) · [Conventions](#conventions)

</div>

---

## Mission

```text
LAUNCH  [░░░░░░░░░░░░░░░░░░░░]  0 / 10   (0%)
```

> 완벽한 앱 하나보다, 세상에 나온 앱 열 개.

```mermaid
flowchart LR
    A([아이디어]) --> B[기획]
    B --> C[개발]
    C --> D[배포]
    D --> E([런칭])
    E -. 피드백 .-> B
```

## Apps

| Slot | App | 한 줄 소개 | Status | Repo |
|:---:|---|---|:---:|---|
| `01` | 언제돼 | 모임 시간 조율 서비스 | 🔵 | [`unje`](https://github.com/idea-gongbang/unje) |
| `02` | — | — | ⚪ | — |
| `03` | — | — | ⚪ | — |
| `04` | — | — | ⚪ | — |
| `05` | — | — | ⚪ | — |
| `06` | — | — | ⚪ | — |
| `07` | — | — | ⚪ | — |
| `08` | — | — | ⚪ | — |
| `09` | — | — | ⚪ | — |
| `10` | — | — | ⚪ | — |

<sub>⚪ 빈 슬롯 · 🟡 기획 중 · 🔵 개발 중 · 🟢 런칭</sub>

## Infrastructure

맥북 한 대 위의 Kubernetes 클러스터에 모든 앱을 올리고, 외부 트래픽은 Cloudflare Tunnel로만 받는다.
공유기 포트포워딩도, 공인 IP도 필요 없다.

```mermaid
flowchart LR
    User([사용자]) -- HTTPS --> CF[Cloudflare Edge]
    CF == Tunnel ==> CFD

    subgraph Mac["MacBook · lid closed · 24/7"]
        subgraph K8s["Kubernetes"]
            CFD[cloudflared] --> TR[Traefik]
            TR --> SVC[Service]
            SVC --> POD[App Pods]
            ARGO[Argo CD]
        end
    end

    Dev[개발 머신] -- git push --> GH[(GitHub)]
    GH -- CI --> REG[(GHCR)]
    ARGO -. deploy 브랜치를 가져옴 .-> GH
    POD -. 이미지 .-> REG
```

| Layer | 구성 | 비고 |
|---|---|---|
| Hardware | 남는 MacBook 1대 | 클램셸 모드, 상시 가동 |
| Orchestration | Kubernetes (k3d) | 클러스터 `gongbang` 하나를 모든 앱이 같이 쓴다 |
| Ingress | Cloudflare Tunnel (`cloudflared`) → Traefik | 아웃바운드 연결만 사용, 인바운드 포트 0개. 호스트네임으로 앱을 가른다 |
| Domain | `ideagongbang.com` | 앱마다 서브도메인 하나 |
| Source | GitHub `idea-gongbang` | 앱 레포는 비공개 |
| Deploy | GitHub Actions → GHCR → Argo CD | `main`에 병합하면 CI가 이미지를 올리고 `deploy` 브랜치를 갱신한다. Argo CD가 그 브랜치를 클러스터에 반영한다 |
| Monitoring | Prometheus, Loki, Grafana | 클러스터 공용 |

## Server Map

앱 하나 = 네임스페이스 하나 = 호스트네임 하나.

| Slot | App | Namespace | Hostname | Service |
|:---:|---|---|---|---|
| `01` | 언제돼 | `unje` | `unje.ideagongbang.com` | `web:3000`, `api:8000` (`/api`) |

<sub>앱을 배포할 때마다 한 줄씩 추가한다.</sub>

> [!WARNING]
> 터널 토큰과 API 키는 이 문서에 적지 않는다. Kubernetes Secret으로만 관리한다.

## Conventions

**Repository**

| 레포 | 용도 |
|---|---|
| `<app>` | 앱 하나당 레포 하나, 이름은 kebab-case. 그 앱의 Kubernetes 매니페스트(`k8s/`)도 여기에 둔다 |
| `infra` | 공용 클러스터 설정 (Traefik, 터널, Argo CD, 모니터링). 아직 레포로 올리지 않았다 |
| `.github` | 이 문서 |

**Branch** · GitHub Flow

```text
main ──●────────●────────●──▶   항상 배포 가능한 상태
        \      /
         ●──●─┘                 <type>/<설명>  →  Squash and merge
```

**Commit** · Conventional Commits, 제목 50자 이내

| Type | 용도 |
|---|---|
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변화 없는 구조 개선 |
| `docs` | 문서 |
| `test` | 테스트 |
| `chore` | 빌드, 설정, 의존성 |

---

<div align="center">
<sub>since 2026.11 · built on a spare MacBook</sub>
</div>
