# 업로드 체크리스트

현재 상태: GitHub `drhoo-cloud/nad-precursor-criterion`에 공개 중.
Zenodo 보관 완료 — **Concept DOI `10.5281/zenodo.22783930`**.

| 릴리스 | 버전 DOI |
|---|---|
| v2.5.0 | 10.5281/zenodo.22783931 |
| v2.5.1 | 10.5281/zenodo.22784277 |
| v3.0.0 | 10.5281/zenodo.22804034 |
| v3.0.1 | 10.5281/zenodo.22994455 |
| v4.0 | 10.5281/zenodo.23691197 |
| **v4.0.1** | 이번에 발행 |

원고에는 **Concept DOI**를 쓴다. 버전이 늘어도 바뀌지 않는다.

## A. 올리기 전에 로컬에서 확인

```bash
python3 verify_values.py
```

출력의 왼쪽(계산값)과 오른쪽(논문에 적힌 값)이 모두 같아야 한다. 하나라도 다르면 올리지 않는다.

```bash
python3 figure_1.py
python3 figures_3_4.py
python3 figure_prisma_flow.py
python3 graphical_abstract.py
```

네 스크립트가 `figures/`에 파일을 쓴다. `.gitignore`가 출력물을 제외하므로 커밋되지 않는다.
예외는 원고가 공개 기록에서 인용하는 그림 두 개(`Figure_PRISMA_flow.eps`, `Figure_trial_nodes_log.eps`)로, 저장소에 포함한다.

**서체** — 스크립트는 `Nimbus Sans`를 쓰고, `_fontreg.py`가 Ghostscript에 딸려 오는
URW base-35 세트에서 이를 등록한다. 둘 다 없으면 스크립트 머리의 `FONT` 값을 로컬에 있는
Helvetica 계열로 바꾼다.

## B. v4.0.1 반영 사항

계산 결과와 데이터 값은 v4.0과 같다. 바뀐 것은 이름과 설명뿐이다.

- `AI_USE.md`를 원고의 AI 선언문(언어·가독성 개선, 계산·작도 스크립트 작성)에 맞춰 다시 정리
- `MODEL_NOTES.md`에서 저자 검증을 거치지 않은 3절(두 반론)을 삭제하고 절 번호 조정
- `DEPOSIT_MAP.md`를 원고 v1.4의 15개 인용 위치에 맞춰 수정
- 예전 보충자료 명칭 제거: `data/table_S*.csv` → `table_B1_*`, `table_B2_*`, `table_C1_*`, `figure4a_*`, `figure4b_*` 등, `figure_s2_prisma.py` → `figure_prisma_flow.py`, EPS 제목 정리, PRISMA-ScR 체크리스트의 위치 표기를 현재 원고와 `AUDIT_NOTES.md` 기준으로 갱신
- 저자명 `Shin, Min Kyung`으로 원고와 통일, README의 `figures/` 설명 수정

## C. 커밋과 릴리스

```bash
git add -A
git commit -m "v4.0.1: align AI record, deposit map and file names with the submitted article"
git push
```

Releases → Draft a new release
- Tag `v4.0.1` → **Create new tag: v4.0.1 on publish**
- Title `Deposited record (v4.0.1, Biochemical Pharmacology submission)`
- 본문에 B의 변경 사항을 적는다

**Zenodo 스위치는 이미 ON이므로** 릴리스를 발행하면 자동으로 보관되고, Concept DOI는
새 버전을 가리킨다. 원고의 DOI는 고칠 필요가 없다.

## D. 원고 쪽 DOI — 이미 반영됨

| 파일 | 위치 |
|---|---|
| `BP_Manuscript_v1.4.docx` | Data availability · 참고문헌 말미 `[dataset]` |

참고문헌 말미의 데이터 인용은 번호 목록 밖에 둔다(Elsevier는 조판 시 `[dataset]` 태그를 제거한다).

```
[dataset] Sun Z, Nguyen TTM, Kim J-W et al. Analysis code, literature-audit record
and trial extraction for: NAD+ precursors - route, product inhibition and deficit, not dose.
Zenodo, 2026. doi:10.5281/zenodo.22783930.
```

## E. 저장소에 일부러 넣지 않은 것

- **Figure 2 작도 스크립트** — 손으로 그린 경로 도식. 원자료는 `data/figure2_trial_nodes.csv`
- **원고 본문** — 출판사 권리 대상. 코드와 자료만 MIT
- **저작권 있는 원문 PDF** — 감사 기록은 PMID로만 식별한다
