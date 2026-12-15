# Community Launch Posts (Ready to Publish)

Ready-to-paste drafts for platforms that require authenticated browser posting.

- Long-form engineering post (Dev.to): [dev-to-launch-post.md](dev-to-launch-post.md)

---

## 1. GeekNews (한국어)

**URL:** `https://github.com/KeiaiLab/mongodb-operator`  
**Title:** `쿠버네티스에서 바닐라 MongoDB 9.0 샤드 클러스터 + mongot($vectorSearch) 운영하는 경량 MIT 오퍼레이터`

**Body (요약문):**

```text
쿠버네티스에서 공식 바닐라 mongo 8.0~9.0 이미지를 선언적으로 운영하기 위해 만든 MIT 라이선스 Go 오퍼레이터입니다.

- 공식 MongoDB Community Operator는 샤딩·백업이 Enterprise 전용이고, Percona Operator는 Percona Server 기반이라 공식 바닐라 mongo + 샤딩 + 자체 $search/$vectorSearch(mongot) 조합을 가볍게 운영할 수 있는 도구가 필요해 직접 개발했습니다.
- ReplicaSet과 Sharded Cluster(선언적 샤드 확장 sh.addShard)를 지원하며, 모든 MongoDB 제어는 kubectl exec 셸 스크립트 대신 mongo-go-driver/v2로 직접 처리합니다.
- 5샤드 × 3멤버(Ceph RBD) 프로덕션 환경에서 Community mongot을 붙이며 겪은 문제들을 반영했습니다:
  1) mongot이 내용이 같아도 configJournal.json을 초당 1회 이상 fsync해 RBD 쓰기 부하가 급증하던 문제를 파생 인덱스 재동기화 특성(emptyDir{medium: Memory}) 옵션으로 해소
  2) 롤링 재시작 시 mongot 인덱스 readiness 체크로 전 멤버가 동시 NotReady가 되는 PDB 교착을 초기 기동 게이팅으로 해결
- 솔직한 비교: 지금 당장 검증된 S3/PITR 백업이 최우선이라면 Percona Operator(PBM)를 추천합니다(본 프로젝트의 MongoDBBackup은 아직 실험적 단계로 기본 비활성화). 바닐라 mongo 8.0~9.0 + 샤딩 + 자체 $vectorSearch(mongot) 실험/운영이 목표인 분들께 적합합니다.

Artifact Hub (Verified Publisher / 서명 차트): https://artifacthub.io/packages/helm/keiailab/mongodb-operator
```

---

## 2. Reddit (`r/kubernetes`)

**Title:** `Lessons from building an MIT Kubernetes operator for vanilla MongoDB 8.0–9.0 + self-managed mongot ($vectorSearch)`

**Body:**

```markdown
We built and open-sourced [keiailab/mongodb-operator](https://github.com/KeiaiLab/mongodb-operator) (MIT) to run **official vanilla `mongo` 8.0–9.0** ReplicaSets, Sharded Clusters, and self-managed `$search` / `$vectorSearch` (`mongot` sidecars, Public Preview) on Kubernetes using pure Go (`mongo-go-driver/v2`) instead of `kubectl exec` scripts.

**Upfront honesty:** If your #1 requirement today is battle-tested automated S3/PITR backups, use the **Percona Operator for MongoDB** (PBM is much more mature — our `MongoDBBackup` controller is experimental and gated off by default). We built this because we wanted vanilla `mongo` 8/9 images, built-in shard scale-out (`sh.addShard()`), and declarative `mongot` search without Enterprise Ops Manager.

A few real-world things we ran into on a 5-shard × 3-member cluster on Ceph RBD:

1. **`mongot` `configJournal.json` fsync storm:** Community `mongot` rewrites and `fsync`s `configJournal.json` >1×/sec even when idle. On Ceph RBD that turned into 13–16 replicated writes/sec per member (~half of pool writes). Since `mongot` state is derived from `mongod` and rebuilds on restart, we added an opt-in annotation (`search.mongodb.keiailab.com/mongot-data-memory: "2Gi"`) to move `/var/lib/mongot` to a bounded `emptyDir{medium: Memory}`.
2. **Search readiness vs. PDB deadlocks:** Restarting one peer causes remaining `mongot` sidecars to temporarily drop `queryable` while re-syncing. Checking `queryable` on every probe tick dropped all 3 shard members at once (`PDB available = 0`). We switched `MemberState` readiness to gate container startup on search readiness once, then track `hello` (`PRIMARY`/`SECONDARY`) steady-state.
3. **StatefulSet `volumeClaimTemplates` updates:** Orphan-recreating the StatefulSet with UID/resourceVersion preconditions lets new members pick up storage size/class changes without deleting existing PVCs.

- GitHub: https://github.com/KeiaiLab/mongodb-operator
- Artifact Hub (signed Helm chart): https://artifacthub.io/packages/helm/keiailab/mongodb-operator
- Search guide: https://github.com/KeiaiLab/mongodb-operator/blob/main/docs/advanced/search.md

Happy to hear feedback or edge cases from anyone else running MongoDB 8/9 or `mongot` on Kubernetes.
```

---

## 3. Hacker News (`Show HN`)

**Title:** `Show HN: MIT Kubernetes operator for vanilla MongoDB 8/9 and mongot vector search`  
**URL:** `https://github.com/KeiaiLab/mongodb-operator`

**First comment:**

```text
Hi HN — I built mongodb-operator (MIT, Go) to manage official vanilla mongo 8.0–9.0 ReplicaSets, Sharded Clusters, and self-managed $search/$vectorSearch (Community mongot sidecars) on Kubernetes.

A quick honest comparison with existing options:
- If you need production-mature S3/PITR backups today, Percona Operator for MongoDB (with PBM) is the right choice — our MongoDBBackup CRD is still experimental and gated off by default.
- MongoDB's official Community Operator is great for ReplicaSets, but sharded cluster management is Enterprise-only.

Where this operator focuses is managing vanilla mongo 8.0–9.0 topologies via mongo-go-driver/v2 (no kubectl exec), declarative shard scale-out (sh.addShard), and Public Preview CRDs (MongoDBSearch / MongoDBSearchIndex) for self-managed full-text and vector search.

Some practical lessons baked in from running a 5-shard cluster on Ceph RBD:
- Bounding mongot's /var/lib/mongot in emptyDir{medium: Memory} via annotation to eliminate >1Hz configJournal.json fsync amplification on network block storage.
- One-shot search index readiness gating on pod startup so rolling restarts don't trigger shard-wide PDB deadlocks.

Artifact Hub (Verified Publisher / signed chart): https://artifacthub.io/packages/helm/keiailab/mongodb-operator
Would appreciate any feedback on the CRD design, readiness model, or rough edges.
```
