# LMC-5 · AI 에이전트를 위한 장기 기억

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

“오늘은 커피 뭘로 주문할까?” 요즘 즐겨 마시는 라테가 떠오릅니다. “우리 처음 만났을 때 내가 마시던 커피가 뭐였지?” 그때는 아메리카노였습니다. 같은 사람의 커피 취향을 묻더라도 어느 시점이냐에 따라 답이 달라집니다.

LMC-5는 AI 에이전트가 새 대화에서도 이전 대화의 기억을 이어 가도록 돕습니다. 같은 `fact_key`로 취향을 갱신하면 라테가 현재 취향으로 등록되고, 아메리카노를 좋아했던 기록은 이력에 남습니다.

[브라우저에서 체험하기(영문)](https://wuxuyun0606-collab.github.io/lmc-5/#labs) · [설계 원리](docs/CONNECTING_XYZEM.md) · [설치 및 운영 가이드](docs/DEPLOYMENT.md)

데모의 **Z** 탭에서 **Write Updated Fact**를 누른 뒤 **Ask Current State**와 **Ask Historical Question**을 번갈아 눌러 보세요. 질문에 따라 어떤 기록을 선택하는지 확인할 수 있습니다. 이 데모는 브라우저에서 실행되는 시뮬레이션입니다.

## 기억을 다루는 다섯 가지 축

| 축 | 하는 일 |
| --- | --- |
| X · 시간 순서 | 여러 대화에 걸친 사건을 일어난 순서대로 연결합니다. |
| Y · 관계 | 주제나 사건이 같은 기록을 따라가며 검색어가 없는 관련 기록까지 찾습니다. |
| Z · 유효 기간 | 지금도 유효한 사실과 과거에만 유효했던 사실을 구분합니다. |
| E · 경험 | 직접 경험한 에이전트가 판단을 망설인 이유와 다음에 확인할 점을 자기 말로 남깁니다. |
| M · 야간 정리 | 반복되는 로그의 우선순위를 낮추고 이름처럼 중요한 기록을 보호합니다. |

## SQLite에서 두 단계로 관련 기록 찾기

Git과 SQLite FTS5를 지원하는 Python 3.9 이상이 필요합니다. macOS 또는 Linux 터미널에서 아래 명령을 실행하세요. 외부 데이터베이스나 API 키는 필요하지 않습니다.

```sh
git clone https://github.com/wuxuyun0606-collab/lmc-5.git
cd lmc-5
PYTHONPATH=src python3 examples/two_hop_graph.py
```

성공하면 `OK: two-hop typed graph expansion is working`이 표시됩니다. `rollback`을 검색하면 롤백 정책에서 같은 주제를 다루는 점검표로, 다시 같은 장애를 다룬 회고록으로 이어집니다. 마지막에 찾은 `Hop 2: incident retrospective`에는 검색어가 들어 있지 않습니다.

[예제 코드](examples/two_hop_graph.py)는 임시 데이터베이스를 사용합니다. 실제로 대화 간에 기억을 유지하려면 저장할 때와 검색할 때 같은 SQLite 파일을 지정하세요. [PostgreSQL과 pgvector를 사용하는 방법](extras/pgvector_backend/README.md)도 안내합니다.

[평가 방법과 결과](eval/README.md) · [라이선스(AGPL-3.0-or-later)](LICENSING.md)
