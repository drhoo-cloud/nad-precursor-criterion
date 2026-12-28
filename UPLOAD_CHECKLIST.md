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
| v4.0.1 | 10.5281/zenodo.25478850 |
| **v4.1.0** | 이번에 발행 |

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

## B. v4.1.0 반영 사항 (Biomedicine & Pharmacotherapy 원고 v1.7 기준)

계산 결과와 입력값은 v4.0.1과 같다. 바뀐 것은 그림의 모양·번호와 문서의 표·참고문헌 표기다.

- `figures_3_4.py`를 제출한 그림 3·4와 같은 모양으로 다시 작성: 니코틴아마이드 축을 1 µmol L⁻¹–30 mmol L⁻¹ 로그 축으로, 피부 사용 농도 띠(1–30 mmol L⁻¹), 그림 4a의 117배 표시, 그림 4b의 비례 반응선(η = 1)과 측정 η 범례. 쓰지 않던 옛 그림 1 코드 삭제
- `figure_1.py`: 그림 1의 Ref. 열을 현재 원고(v1.7) 참고문헌 번호로 수정(예전 원고 번호 5,6 / 70 / 15 / 19 / 22 / 23 / 24 / 35 → 12,13 / 69 / 5 / 24 / 45 / 3 / 40 / 4), "no change" 글자가 기준선과 겹치던 것 수정. 원고용 그림 1도 같은 스크립트로 다시 만듦
- `graphical_abstract.py`: 새 제목에 맞춰 글을 수정. 머리 제목, 패널 제목(1 Metabolic branch and route · 2 Tissue state and the criterion · 3 Dose: the verdict), 경로 설명을 별도 상자로 정리(패널 밖으로 넘치던 글 수정), 하단 문구 "Metabolic branch, route and tissue state decide; the dose does not." 원고용 그래픽 초록도 같은 스크립트로 다시 만듦
- `data/` CSV의 숫자 참고문헌(예전 원고 번호)을 저자·연도로 바꿈: `figure1_plotted_values.csv`, `located_series_verdicts.csv`, `table_B1_enzyme_parameters.csv`, `table_C1_*.csv`. 원고 번호가 바뀌어도 맞도록
- `data/figure4a_output_ratio.csv`, `data/figure4b_eta_req_by_M.csv`에 새 축 범위의 행(1, 10, 3000, 10000, 30000 µmol L⁻¹) 추가
- 원고 개편에 맞춰 표·부록 번호 수정: 옛 표 1(문헌 감사) → 보충자료 Table S3, 옛 표 2 입력값 → 표 1, 계산값 → 보충 Table A.1, 표 3 삭제(→ §6.4), 부록 A–C → 보충자료 부록 A–C
  - 대상: `README.md`, `VERIFICATION.md`, `MODEL_NOTES.md`, `AUDIT_NOTES.md`, `AI_USE.md`, `verify_values.py`(출력 라벨), `audit/prisma_scr_checklist.csv`(위치 8곳)
- `figure_prisma_flow.py`의 "denominator for Table 1" → "Table S3", `figures/Figure_PRISMA_flow.eps` 재생성
- `DEPOSIT_MAP.md`를 원고 v1.7의 인용 11곳과 보충자료 인용 3곳에 맞춰 다시 작성
- `.zenodo.json`, `CITATION.cff`: 버전 4.1.0, 투고 저널 표기를 Biomedicine & Pharmacotherapy로, 제목을 새 원고 제목("NAD⁺ precursors depend on metabolic branch, route and tissue state, not dose …")에 맞춤. `README.md`, `verify_values.py`의 제목 표기도 같이 수정

## C. 커밋과 릴리스

```bash
git add -A
git commit -m "v4.1.0: Figures 3-4 script matches the submitted figures; numbering and title follow the B&P manuscript v1.7"
git push
```

Releases → Draft a new release
- Tag `v4.1.0` → **Create new tag: v4.1.0 on publish**
- Title `Deposited record (v4.1.0, Biomedicine & Pharmacotherapy submission)`
- 본문에 B의 변경 사항을 적는다

**Zenodo 스위치는 이미 ON이므로** 릴리스를 발행하면 자동으로 보관되고, Concept DOI는
새 버전을 가리킨다. 원고의 DOI는 고칠 필요가 없다.

## D. 원고 쪽 DOI — 이미 반영됨

| 파일 | 위치 |
|---|---|
| `BMP_Manuscript_v1.7.docx` | Data availability · 참고문헌 말미 `[dataset]` |
| `BMP_Supplementary_Material_v1.7.docx` | 첫 쪽 |

```
[dataset] Sun Z, Nguyen TTM, Kim J-W et al. Analysis code, literature-audit record
and trial extraction for: NAD+ precursors depend on metabolic branch, route and tissue state, not dose.
Zenodo, 2026. doi:10.5281/zenodo.22783930.
```

## E. 저장소에 일부러 넣지 않은 것

- **Figure 2 작도 스크립트** — 손으로 그린 경로 도식. 원자료는 `data/figure2_trial_nodes.csv`
- **원고 본문** — 출판사 권리 대상. 코드와 자료만 MIT
- **저작권 있는 원문 PDF** — 감사 기록은 PMID로만 식별한다
