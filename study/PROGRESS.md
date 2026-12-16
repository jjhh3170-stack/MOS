# 📍 공부 진도 (PROGRESS)

> 이 파일은 Kiro와의 공부 진행 상황을 기록합니다. 새 세션에서 Kiro가 이 파일을 먼저 읽고 이어서 진행합니다.

## 기본 정보
- **과목**: 반도체공학 (물리전자) — 기말고사
- **범위**: MOSFET (교재 물리전자 10장, 11장)
- **공부 저장소**: https://github.com/jjhh3170-stack/MOS (노트·진도·스크립트·교재 PDF)
- **원본 자료 저장소**: https://github.com/kkhjyj05-tech/final-semi_engeenring (읽기 전용)
- **진행 기준 자료**: `KHU_CH10_MOSFET_Fundamentals_Part1_M (1).pdf` (슬라이드 PPT)
- **보조 자료**: 교재 PDF (물리전자 10장/11장) — **스캔 이미지 PDF**라 텍스트 추출 불가 → 이미지로 렌더링해서 읽어야 함

## 중요 환경 메모
- 교재 PDF(물리전자 10·11장)는 **텍스트 레이어가 없는 스캔본**. `pdftotext` / `get_text()`로 0자 추출됨.
- 반드시 **PyMuPDF로 페이지를 PNG 렌더링** 후 이미지로 읽을 것.
- `/root/.local/lib`는 읽기전용 → pip 설치 시 `--target=/projects/sandbox/.pylibs` 사용.
- 한글 파일명은 heredoc에 직접 넣으면 깨짐 → `glob` + `unicodedata.normalize('NFC', ...)` 로 선택할 것.
- 셋업/변환은 `study/setup_and_convert.sh` 한 번에 실행. 수동 렌더는 PyMuPDF `get_pixmap(dpi=100)`.
- **보강 PDF들(SCE_Neamen, Body Effect, 동작원리-III)도 한글은 텍스트 깨짐 → PNG 렌더해서 이미지로 읽을 것.** (영문 키워드/수식만 텍스트로 잡힘)

## 📂 저장소 자료 목록 (main 브랜치 PDF)
- `KHU_CH10_MOSFET_Fundamentals_Part1_M.pdf` (44p) — MOS 구조/C-V/문턱전압 (기준 PPT)
- `KHU_CH10_MOSFET_Fundamentals_Part2_M1.pdf` (21p) — CH10 후반
- `KHU_CH11_MOSFET_Additional_Concepts_M.pdf` (52p) — 단채널 효과(subthreshold 식11.1, CLM 식11.2·11.3, DIBL 정의, ΔV_T Ex11.3, punchthrough, LDD, hot electron)
- `SCE_Neamen_KHU 2.pdf` (14p) ★보강 — 단채널 4대 효과 종합(Charge Sharing 사다리꼴, ΔV_T 유도, 수치표, DIBL, Punch-through, Surface Scattering, Summary)
- `보강자료-NMOSFET_Body_Effect...pdf` (13p) ★보강 — Body(Back-Bias) Effect: V_th·γ 식, RBB/FBB, 밴드도, 회로 함의
- `MOSFET_동작원리-보강3...pdf` (47p) ★보강 — Subthreshold Swing 완전 유도(Poisson→Eq.3.37, S@300K 표, C_it/D_it), MOSFET I-V, punchthrough 등

## 수학 표기 규칙 (사용자 선호)
- LaTeX 금지($...$, \omega 등 깨짐). **Unicode 평문**으로: ω, λ, μ, φ, ε, √, ², ₀, 아래첨자 등.

---

## ✅ 진행 현황

### CH10 Part1 (슬라이드 44장)
| 구간 | 내용 | 상태 |
|------|------|------|
| slide 1~3 | 표지 / 용어정리 / 목차 | ✅ 완료 |
| slide 4 | 10.1 MOS 구조 (M-O-S, tox, εox) | ✅ 완료 |
| slide 5~6 | 10.1.1 축적/공핍 (p형, 그림10.2/10.3) | ✅ 완료 |
| slide 7 | 10.1.1 에너지밴드 (p형, 그림10.4) | ✅ 완료 |
| slide 8 | 반전(inversion), x_dT (그림10.5) | ✅ 완료 |
| slide 9 | n형 기판 (그림10.6) | ✅ 완료 |
| slide 10 | 10.1.2 공핍층 두께, 식10.4·10.5 (그림10.7) | ✅ 완료 |
| **slide 11** | (공핍폭 공식 정리 추정) | ⬜ **다음 시작 지점** |
| slide 12 | 예제 ① x_dT 계산 (T=300K, Na=1e16) | ⬜ 예정 |
| slide 13~44 | φms, 평탄대전압, 문턱전압, C-V, MOSFET 동작 | ⬜ 예정 |

### 교재 페이지 대응 (물리전자 10장)
- tb10/p03 = 교재 377쪽 (그림10.2/10.3)
- tb10/p05 = 교재 379쪽 (그림10.5 반전, 그림10.6 n형)
- tb10/p06 = 교재 380쪽 (10.1.2, 식10.4·10.5)
- tb10/p07 = 교재 381쪽 (그림10.8 φs, 그림10.9 문턱반전점, 식10.6 x_dT)

### CH11 + 보강자료 (단채널 효과 — 실제 출제 범위) ✅ 완독
| 자료 | 내용 | 상태 |
|------|------|------|
| SCE_Neamen 전체 | Charge Sharing / ΔV_T 유도 / 수치표 / DIBL / Punch-through / Surface Scattering / Summary | ✅ 완료 |
| Body Effect 전체 | V_th·γ·민감도 식, RBB/FBB 비교, 밴드도, 회로 함의 | ✅ 완료 |
| 동작원리-III (SS) | Poisson→Qs→diffusion 전류→Eq.3.37 SS 유도, S@300K 표, C_it/D_it | ✅ 완료 |
| CH11 slide 4~9 | subthreshold 식11.1, CLM 식11.2·11.3 | ✅ 완료 |
| CH11 slide 27~28,39~41 | ΔV_T Ex11.3, punchthrough Ex, LDD | ✅ 완료 |

### ★ 공식 예시문제 확보 (study/EXAM_SAMPLE_OFFICIAL.md) ★
- 교수님 배포 공식 예시문제(객5+주5, 정답·채점기준 포함) 전문 정리.
- **시험: 12/16(수) 16:30–18:00, 111호. 계산기+A4 치팅페이퍼 1장 가능.**
- 객관식 공식 정답: 1③ 2③ 3② 4② 5③ (전부 내 풀이와 일치).
- ⚠️ 문5 ㄹ 반박은 공식 논리 "저전압(~1V) 시대엔 GIDL 중요성 오히려 감소"로 작성할 것.
- 주관식 수치 전부 검산 완료: 문7 Nt≈3.3e11 cm⁻²eV⁻¹ / 문9 ΔVt −68mV(0.25μm)·−17mV(1.0μm) / 문10 DIBL≈95 mV/V.

### 모의 기출 5문제 풀이 완료 (STUDY_NOTES.md 섹션 A~E)
- 문1: SS 계산 → ③ 77.4 mV/dec  (S=59.6×1.3)
- 문2: velocity saturation → ③ (I_Dsat ∝ (V_GS−V_T) 선형)
- 문3: log I_D–V_G, L=0.35μm, S유지+평행이동 → ② DIBL
- 문4: 단채널 억제 trade-off 틀린 것 → ② (도핑↑→산란↑→이동도 감소)
- 문5: GIDL 옳은 것 → ③ (ㄱㄴㄷ 옳음, ㄹ 틀림 — 공식 논리: 저전압 시대 GIDL 중요성 감소)

---

## 🔖 다음에 할 일
1. `bash study/setup_and_convert.sh` 또는 PyMuPDF로 PNG 재생성(보강 PDF 포함).
2. 단채널 효과 파트(CH11+보강)는 완독 → 복습·추가 문제풀이 중심.
3. **미완**: CH10 Part1 slide 11~44 (φms/평탄대전압/C-V/MOSFET 동작), CH10 Part2(21p) 전체. 기본기 보강 필요시 이쪽.
4. 새 내용은 `study/STUDY_NOTES.md`에 추가하고 이 표 갱신.
