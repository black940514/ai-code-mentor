# 🎓 AI Code Mentor

> **"AI가 짜준 코드, 진짜 이해하고 쓰고 있나요?"**

[![claude-code](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai)
[![license](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![language](https://img.shields.io/badge/Language-%ED%95%9C%EA%B5%AD%EC%96%B4-red)](README.md)

---

## ⚡ 30초 빠른 시작

### 1단계: 설치
터미널에서 실행:
```bash
# 추천 방법: Claude Code marketplace에서 설치
claude plugin add ai-code-mentor

# 또는 수동 설치
cp ai-code-mentor.md ~/.claude/commands/
```

### 2단계: 사용
Claude Code에서 자연어로 물어보세요:
```
"이 코드 설명해줘"
"왜 이 값을 선택했을까?"
"이 줄 없으면 뭐가 안돼?"
```

### 3단계: 완료
**끝!** 이제 AI가 짜준 코드를 진짜 이해할 수 있습니다.

**더 자세히:** 아래의 "사용법" 섹션으로 이동

---

## 🤔 왜 이 스킬이 필요한가?

AI 시대에 **코드를 복붙만 하고 원리를 모르는 개발자**가 늘고 있습니다.
- ChatGPT에게 "회귀 모델 만들어줘" → 복사 붙여넣기
- 작동은 하지만... 왜 이렇게 했는지는 모름
- 나중에 문제가 생기면? 손도 못 씀

**이 스킬은 다릅니다.**
**모든 코드 라인의 "왜?"에 답하고, 진짜 이해했는지 확인합니다.**

---

## ✨ 핵심 철학

```
❌ 나쁜 설명
"이 코드는 데이터를 정규화합니다"

✅ 좋은 설명
"신경망 가중치가 -1~1로 초기화되어 있어서, 0-255 픽셀값을 그대로 넣으면
gradient가 폭발합니다. 그래서 0-1로 맞춰주는 거예요."
```

**항상 "왜?"를 먼저 설명합니다.**

---

## 🚀 주요 기능

| 기능 | 설명 | 사용 시나리오 |
|------|------|-------------|
| 🔍 **line-by-line** | 라인별 정확한 해석 | "이 한 줄이 뭐 하는 건가요?" |
| 🎯 **deep** | 함수/클래스 심층 분석 | "전체 로직을 이해하고 싶어요" |
| 📝 **quiz** | 이해도 확인 퀴즈 | "내가 정말 이해했나 테스트해줘" |
| ❓ **why** | 특정 라인 "왜?" 질문 | "왜 이 값을 선택했을까?" |
| 🔥 **break-it** | "망하면?" 모드 | "이 코드 없으면 뭐가 안돼?" |
| 📜 **origins** | 코드 계보 추적 | "이 패턴이 어디서 나온 거야?" |

---

## 💻 설치 방법

### 추천 방법: Marketplace에서 설치
가장 간단한 방법입니다.

```bash
claude plugin add ai-code-mentor
```

### 대안: 수동 설치
Marketplace를 사용할 수 없는 경우:

```bash
# 1. 스킬 파일 준비
cp ai-code-mentor.md ~/.claude/commands/

# 2. Claude Code에서 활성화
# Claude Code CLI에서:
/oh-my-claudecode:load-skill ai-code-mentor
```

### 설치 확인
다음 명령어로 설치 완료를 확인할 수 있습니다:
```bash
# 설치된 스킬 목록 확인
claude plugin list
```

---

## 📖 사용법

### 기본 사용: 자연어 물어보기 (추천!)

명령어 없이 Claude Code에서 자연스럽게 물어보세요:

```
Q: 이 model.py 파일 설명해줄 수 있어?
A: [전체 파일 라인별 분석]

Q: 15번 줄이 뭐 하는 거야?
A: [해당 라인 상세 설명]

Q: 이 함수가 없으면 뭐가 안돼?
A: [부정적 시나리오 분석]
```

### 명령어 사용: 라인별 해석 (더 명확한 제어)

명령어를 원하면 아래를 사용하세요:

```bash
# Python 파일 전체 라인별 분석
/ai-code-mentor line-by-line model.py

# 특정 라인 범위만 분석
/ai-code-mentor line-by-line model.py:1-50
```

**출력 예시:**
```
┌─────────────────────────────────────────────────────┐
│ Line 15: optimizer = torch.optim.Adam(...)          │
├─────────────────────────────────────────────────────┤
│ 뭐: Adam 옵티마이저 생성                             │
│ 왜: SGD보다 수렴 빠르고, 학습률 튜닝 덜 민감         │
│ 이 코드에서: pretrained 모델 fine-tuning            │
│ 만약 1e-2면?: 기존 가중치가 망가질 수 있음          │
└─────────────────────────────────────────────────────┘
```

### 깊이 있는 분석: 함수/클래스

```bash
# 특정 함수만 깊게 분석
/ai-code-mentor deep train.py:train_epoch

# 클래스 전체 분석
/ai-code-mentor deep model.py:ResNetBlock
```

**분석 내용:**
- 함수의 전체 흐름도
- 각 파라미터가 왜 필요한지
- 이 함수가 없으면 어떻게 되는지
- 실무에서 자주 하는 실수

### 이해도 확인: 퀴즈

```bash
# 이해도 확인 퀴즈 생성
/ai-code-mentor quiz model.py

# 특정 파일만 퀴즈
/ai-code-mentor quiz dataset.py
```

**퀴즈 형식:**
```
Q1. 이 코드에서 shuffle=True인 이유는?
    a) 랜덤성 추가
    b) 순서 패턴 학습 방지 ← 정답
    c) 메모리 효율
    d) 속도 향상

Q2. batch_size를 1로 바꾸면 어떻게 될까요?
    → [자유 답변 후 상세 해설 제공]
```

### 특정 라인 질문: 왜?

```bash
# 42번 줄이 뭐 하는 거야?
/ai-code-mentor why model.py:42

# 특정 함수 내 라인
/ai-code-mentor why train.py:train_epoch:15
```

### 🔥 "망하면?" 모드 (차별화 기능!)

```bash
# 이 줄을 삭제하면 뭐가 안돼?
/ai-code-mentor break-it model.py:42

# 전체 파일에서 위험한 패턴 찾기
/ai-code-mentor break-it train.py
```

**출력 예시:**
```
┌─────────────────────────────────────────────────────┐
│ 🔥 Line 42: model.eval()을 삭제하면?                │
├─────────────────────────────────────────────────────┤
│ → Dropout이 추론 때도 랜덤하게 작동                  │
│ → 같은 입력에 다른 출력 (매번 결과 달라짐)          │
│ → 프로덕션에서 예측 불안정, 디버깅 지옥             │
│ → 위험도: ⭐⭐⭐⭐⭐ (조용한 살인자)               │
└─────────────────────────────────────────────────────┘
```

부정적 결과를 통해 코드의 중요성을 각인시키는 **강력한 학습법**입니다.

### 📜 코드 계보 추적 (차별화 기능!)

```bash
# 이 패턴의 출처가 뭐야?
/ai-code-mentor origins model.py

# 특정 클래스의 계보
/ai-code-mentor origins model.py:ResNet
```

**출력 예시:**
```
┌─────────────────────────────────────────────────────┐
│ 📜 Line 45: self.bn1 = nn.BatchNorm2d(64)           │
├─────────────────────────────────────────────────────┤
│ 논문: "Batch Normalization" (Ioffe & Szegedy, 2015)│
│ 왜 여기?: ResNet 논문에서 Conv-BN-ReLU 순서 확립   │
│ 64인 이유: ResNet 첫 블록 표준 채널 수               │
│ 대안: LayerNorm (Transformer)                       │
│      GroupNorm (작은 배치)                          │
└─────────────────────────────────────────────────────┘
```

AI가 생성한 코드의 근거를 투명하게 제시합니다.

---

## 🎯 분석 모드 상세 설명

### Mode 1: `line-by-line` (기본 라인 해석)

각 라인에 대해 다음을 제공:
- **뭐**: 이 라인이 정확히 하는 일
- **왜**: 이 단계가 없으면 생기는 문제
- **이 프로젝트에서**: 현재 코드베이스 맥락
- **주요 파라미터**: 왜 이 값을 선택했는지

### Mode 2: `deep` (함수/클래스 심층 분석)

전체 그림을 보여줍니다:
- 함수의 입출력 흐름도
- 내부 단계별 설명
- 의존성 및 부작용
- 개선 가능성

### Mode 3: `quiz` (이해도 검증)

다음 형태의 질문:
- **객관식**: "만약 이렇게 바꾸면?"
- **주관식**: "왜 이렇게 했을까?"
- **실전**: "프로덕션에서 어떻게 될까?"

### Mode 4: `why` (깊이 있는 설명)

특정 라인에 대한 "왜" 질문:
- 역사적 배경
- 설계 결정 과정
- 대안과의 비교
- 관련 논문/자료

### Mode 5: `break-it` 🔥 (부정적 시나리오 학습)

"이 코드가 없으면?"을 세 가지로 분석:

**삭제 시나리오:**
```
코드가 없으면:
→ [즉시 현상]
→ [나중의 증상]
→ [디버깅 난이도]
```

**잘못된 변경 시나리오:**
```
이렇게 바꾸면:
→ [어떤 에러가 나는가]
→ [왜 그런가]
→ [어떻게 고칠 건가]
```

**값 변경 시나리오:**
```
이 값을 바꾸면:
→ [초기/나중 증상]
→ [실전 사례]
→ [최적값 찾는 방법]
```

### Mode 6: `origins` 📜 (패턴의 출처)

네 가지 계보 추적:

**논문 계보** 📚
- 논문 제목과 저자
- 해당 섹션
- 원문 직접 인용

**라이브러리 관례** 🔧
- PyTorch/TensorFlow 공식 문서
- 왜 이렇게 설계했는지
- 다른 라이브러리와의 차이

**유명 구현 참조** 🌟
- HuggingFace, PyTorch 공식 구현
- 파일/라인 번호
- 왜 그 구현을 따랐는지

**역사적 이유** 📜
- 2010년대 제약사항
- 현재 관례로 유지되는 이유
- 최신 대안

---

## 🛠️ 지원 프레임워크

### 머신러닝 프레임워크
- ✅ **PyTorch** (가장 상세한 분석)
- ✅ **TensorFlow / Keras**
- ✅ **JAX**
- ✅ **scikit-learn**

### Transformer 기반
- ✅ **HuggingFace Transformers**
- ✅ **PyTorch Lightning**
- ✅ **OpenAI / Anthropic APIs**

### 컴퓨터 비전
- ✅ **OpenCV**
- ✅ **torchvision**
- ✅ **Pillow (PIL)**

### 일반 프로그래밍
- ✅ **Python** (주력)
- ✅ **JavaScript / TypeScript**
- ✅ **Go, Rust** (기본 수준)

---

## 🎓 AI 생성 코드의 흔한 패턴

AI가 자주 생성하지만 **왜 그런지 설명 안 하는** 코드들:

### 패턴 1: 시드 고정
```python
torch.manual_seed(42)
np.random.seed(42)
random.seed(42)
```
**왜?** 실험 재현성. 같은 시드 = 같은 랜덤 결과 = 결과 비교 가능
**42인 이유?** 관례일 뿐, 아무 숫자나 OK. (은하수를 여행하는 히치하이커 레퍼런스)

### 패턴 2: eval() + no_grad() 둘 다?
```python
model.eval()
with torch.no_grad():
    output = model(x)
```
**왜 둘 다?**
- `eval()`: Dropout, BatchNorm 동작 변경
- `no_grad()`: 메모리 절약 (gradient 계산 안 함)
- **하나만 하면 불완전!**

### 패턴 3: num_workers > 0
```python
DataLoader(dataset, num_workers=4, pin_memory=True)
```
**왜?** CPU가 다음 배치 미리 준비 → GPU 대기 시간 감소
**주의:** Windows에서는 오류 날 수 있음 (if __name__ == '__main__' 필요)

### 패턴 4: 이상한 정규화 값
```python
transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
```
**왜 이 숫자?** ImageNet 전체 이미지의 RGB 평균/표준편차
**언제 바꿔야?** 자체 데이터로 처음부터 학습할 때

### 패턴 5: .to(device)
```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)
x = x.to(device)
```
**왜 매번?** 모델과 데이터가 같은 장치에 있어야 연산 가능
**흔한 실수:** 모델만 GPU로 보내고 데이터는 CPU에 둠 → 에러

---

## ❓ 자주 나오는 50가지 "왜?" 질문

### 데이터 관련
| 질문 | 핵심 답변 |
|------|----------|
| **왜 train/val/test로 나누나요?** | val은 튜닝용, test는 최종 평가용. 섞으면 과적합 감지 불가 |
| **왜 shuffle=True인가요?** | 순서 패턴 학습 방지. 단, 시계열은 False |
| **왜 정규화하나요?** | 가중치 초기화가 작은 값이라 큰 입력값은 gradient 폭발 |
| **왜 augmentation?** | 데이터 부족 보완 + 변형에 강건한 모델 |
| **왜 stratified split?** | 클래스 비율 유지. 불균형 데이터에서 중요 |

### 모델 관련
| 질문 | 핵심 답변 |
|------|----------|
| **왜 Dropout?** | 랜덤 뉴런 비활성화 → 특정 뉴런 의존 방지 → 일반화 |
| **왜 BatchNorm?** | 층마다 입력 분포 안정화 → 학습 빠르고 안정적 |
| **왜 ReLU?** | 계산 빠름 + gradient vanishing 방지 (양수에서) |
| **왜 residual connection?** | 깊은 망에서 gradient 흐름 유지 |
| **왜 attention?** | 입력의 중요한 부분에 집중 + 장거리 의존성 |

### 학습 관련
| 질문 | 핵심 답변 |
|------|----------|
| **왜 이 learning rate?** | 너무 크면 발산, 너무 작으면 수렴 안함. 1e-3~1e-4가 시작점 |
| **왜 Adam?** | 적응적 lr + 모멘텀. 대부분 상황에서 무난 |
| **왜 scheduler?** | 처음엔 큰 보폭, 나중엔 작은 보폭으로 미세 조정 |
| **왜 weight decay?** | 가중치 크기 제한 → 과적합 방지 |
| **왜 gradient clipping?** | gradient 폭발 방지. RNN/Transformer에서 중요 |

### 평가 관련
| 질문 | 핵심 답변 |
|------|----------|
| **왜 F1 score?** | 불균형 데이터에서 accuracy보다 공정 |
| **왜 cross-validation?** | 데이터 적을 때 모든 데이터 활용 + 분산 추정 |
| **왜 early stopping?** | 과적합 시작점에서 학습 중단 → 최적 모델 |

---

## 🚨 "망하면?" 모드의 위험도 분류

### 조용히 망가지는 것들 ⭐⭐⭐⭐⭐

```python
model.eval() # 빼먹으면?
# → 에러는 안 나지만 결과가 랜덤
# → 프로덕션 배포 후 발견 = 재앙
```

### 즉시 폭발하는 것들 ⭐

```python
x = x.to(device) # 틀리면?
# → RuntimeError: expected device cuda:0 but got cpu
# → 첫 forward pass에서 바로 발견 (고마워, PyTorch)
```

### 나중에 문제 되는 것들 ⭐⭐⭐

```python
torch.save(model.state_dict(), 'model.pt') # optimizer state 없으면?
# → 학습은 정상 완료
# → 나중에 로드하면 optimizer state 없음
# → Fine-tuning 재시작 = 며칠 날림 (타임 폭탄)
```

---

## 📚 생성되는 산출물

이 스킬을 사용하면 다음이 생성됩니다:

### 1. 설명 문서 (ML_EXPLAINED.md)
프로젝트 루트에 자동 생성:
```markdown
# ML Code Explanation - {project_name}

## 프로젝트 개요
- 프레임워크: {detected_framework}
- 모델 유형: {model_type}
- 데이터 유형: {data_type}

## 아키텍처 다이어그램
[시각적 흐름도]

## 핵심 코드 설명
[각 파일별 상세 분석]
```

### 2. 주석 추가 (Docstring)
코드에 자동으로 추가되는 상세 docstring:
```python
def train_epoch(model, loader, optimizer, criterion):
    """
    한 에폭 학습을 수행합니다.

    이 프로젝트에서의 역할:
    - {project_specific_context}

    왜 이렇게 구현했나:
    - {reasoning}
    """
```

### 3. 이해도 검증 자료
- 객관식 문제
- 주관식 질문
- 해설과 함께 제공

---

## 🤝 기여하기

이 스킬을 더 좋게 만들기 위해 기여해주세요!

### 개선 아이디어
- 더 많은 프레임워크 지원
- 새로운 분석 모드 추가
- 기존 설명 정확도 향상

### 이슈 리포트
버그나 부정확한 설명을 발견하면 이슈를 열어주세요.

### 새로운 패턴 추가
AI가 자주 생성하는 패턴을 발견하면 PR을 보내주세요.

---

## 📝 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능합니다.

---

## 🎯 다음 단계

### 첫 사용자라면?

1. **간단한 파이썬 파일로 시작**
   ```bash
   /ai-code-mentor line-by-line simple_script.py
   ```

2. **퀴즈로 이해도 확인**
   ```bash
   /ai-code-mentor quiz simple_script.py
   ```

3. **"망하면?" 모드로 실감**
   ```bash
   /ai-code-mentor break-it simple_script.py
   ```

### 깊게 배우고 싶다면?

1. **특정 함수 심층 분석**
   ```bash
   /ai-code-mentor deep my_model.py:MyClass
   ```

2. **패턴의 계보 학습**
   ```bash
   /ai-code-mentor origins my_model.py
   ```

3. **특정 라인 "왜?" 질문**
   ```bash
   /ai-code-mentor why my_model.py:25
   ```

---

## 💡 Tip: 최고의 학습 순서

```
1. line-by-line (전체 흐름 이해)
   ↓
2. deep (함수 단위 심층)
   ↓
3. break-it (부정적 시나리오)
   ↓
4. origins (패턴의 근거)
   ↓
5. quiz (스스로 확인)
   ↓
6. why (남은 의문사항)
```

---

## ❓ FAQ

### 설치 & 기본
**Q: Claude Code가 뭔가요?**
A: Anthropic의 공식 CLI 도구입니다. AI Code Mentor는 Claude Code 위에서 작동하는 확장 기능(스킬)입니다.

**Q: 비용이 드나요?**
A: Claude Code를 사용하려면 Claude API 키가 필요합니다. AI Code Mentor 자체는 무료이며, Claude API 사용료만 청구됩니다.

**Q: Windows에서도 작동하나요?**
A: 네! 모든 운영체제(Windows, macOS, Linux)에서 지원합니다.

### 지원하는 언어/프레임워크
**Q: 어떤 프로그래밍 언어를 지원하나요?**
A: Python(가장 상세), JavaScript/TypeScript, Go, Rust, Java 등을 지원합니다.

**Q: PyTorch만 지원하나요?**
A: 아니요! PyTorch, TensorFlow, JAX, scikit-learn 등 주요 프레임워크를 모두 지원합니다.

**Q: 낡은 레거시 코드도 분석 가능한가요?**
A: 당연합니다! 나이가 어떻든 코드는 코드입니다. 분석해드립니다.

### 코드 & 보안
**Q: 다른 AI 모델(GPT, Gemini)이 짜준 코드도 설명해주나요?**
A: 네! GPT, Claude, Gemini 등 모든 AI가 생성한 코드를 분석합니다.

**Q: 회사 코드도 분석할 수 있나요?**
A: 당연합니다! 어떤 코드든 분석 가능합니다. Claude API를 통해 처리되므로 보안 정책을 확인하세요.

**Q: 설명이 정확하지 않으면?**
A: 이슈를 열어주세요. 계속 개선하고 있습니다!

### 고급 기능
**Q: 새로운 프레임워크를 추가할 수 있나요?**
A: 물론! references 디렉토리에 새로운 개념 문서를 추가하면 됩니다.

**Q: 내 팀을 위해 커스터마이징할 수 있나요?**
A: MIT 라이선스이므로 자유롭게 수정하고 배포할 수 있습니다.

---

## 📞 지원

질문이나 제안이 있으면:
- GitHub Issues에 이슈 등록
- 토론 탭에서 아이디어 공유
- PR로 직접 기여

---

**Made with ❤️ for developers who want to truly understand their code.**
