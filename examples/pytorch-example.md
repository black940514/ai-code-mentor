# PyTorch 코드 분석 예시

이 문서는 AI Code Mentor 스킬이 어떻게 코드를 분석하고 설명하는지 보여주는 예시입니다.

## 예시 코드: 간단한 이미지 분류 모델

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# 1. 데이터 준비
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

train_dataset = datasets.MNIST(root='./data', train=True, download=True, transform=transform)
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True, num_workers=2)

# 2. 모델 정의
class SimpleNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(28*28, 128)
        self.fc2 = nn.Linear(128, 10)
        self.dropout = nn.Dropout(0.2)

    def forward(self, x):
        x = x.view(-1, 28*28)
        x = torch.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.fc2(x)
        return x

# 3. 학습 설정
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = SimpleNet().to(device)
optimizer = optim.Adam(model.parameters(), lr=1e-3)
criterion = nn.CrossEntropyLoss()

# 4. 학습 루프
model.train()
for epoch in range(5):
    for batch_idx, (data, target) in enumerate(train_loader):
        data, target = data.to(device), target.to(device)

        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()
```

## AI Code Mentor 분석 예시

### Line 8-10: 데이터 변환 파이프라인

```python
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])
```

**무엇**: 이미지를 텐서로 변환하고 정규화

**왜 필요한가**:
- `ToTensor()`: PIL Image (0-255 픽셀값) → PyTorch Tensor (0-1 범위)
- `Normalize((0.5,), (0.5,))`: 0-1 범위 → -1~1 범위로 재조정
  - 평균 0.5, 표준편차 0.5로 정규화
  - 공식: `(x - 0.5) / 0.5`

**왜 정규화?**:
- 신경망 가중치는 보통 작은 값(-0.1 ~ 0.1)으로 초기화됨
- 0-255 같은 큰 입력값 → gradient 폭발 위험
- -1~1로 맞추면 학습 안정적

**이 프로젝트에서**:
- MNIST는 흑백 이미지 → 채널 1개 → `(0.5,)` 튜플
- RGB라면 `([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])` (ImageNet 통계)

🔥 **만약 정규화 안 하면?**
- 학습 매우 느림 (수렴까지 10배 이상 시간)
- Loss가 튀거나 발산 가능
- Gradient vanishing/exploding 위험

---

### Line 13: DataLoader 설정

```python
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True, num_workers=2)
```

**무엇**: 데이터를 배치로 묶어서 효율적으로 로딩

**파라미터 의미**:
- `batch_size=64`: 한 번에 64개 이미지 처리
  - 너무 작으면: 학습 느림, gradient 불안정
  - 너무 크면: 메모리 부족, 일반화 성능 하락
  - 64는 MNIST 같은 작은 데이터에 적당

- `shuffle=True`: 매 에폭마다 데이터 순서 섞음
  - **왜 중요?**: 순서 패턴 학습 방지
  - 예: 0-9 순서대로 학습하면 마지막 숫자만 잘 맞춤

- `num_workers=2`: 2개 프로세스가 미리 데이터 준비
  - GPU 학습 중에 CPU가 다음 배치 준비
  - 대기 시간 감소 → 학습 속도 2-3배 향상

🔥 **만약 shuffle=False면?**
- 모델이 데이터 순서를 학습
- 일반화 실패, 실전 성능 떨어짐

---

### Line 19: super().__init__()

```python
def __init__(self):
    super().__init__()
```

**무엇**: 부모 클래스(nn.Module) 초기화 호출

**왜 필수?**:
- PyTorch가 내부적으로 파라미터 등록/관리
- 이걸 안 하면 `model.parameters()` 비어있음
- 결과: optimizer가 아무것도 학습 안 함

📜 **계보**: PyTorch nn.Module 디자인 패턴
- 모든 PyTorch 모델의 필수 관례

🔥 **만약 빼먹으면?**
- `RuntimeError: Expected to have finished reduction in the prior iteration...`
- 또는 학습이 전혀 안 됨 (loss 변화 없음)

---

### Line 21: Dropout

```python
self.dropout = nn.Dropout(0.2)
```

**무엇**: 학습 시 랜덤하게 20% 뉴런을 0으로 만듦

**왜?**:
- 특정 뉴런에 과도하게 의존하는 것 방지
- 각 뉴런이 독립적으로 유용한 feature 학습
- 과적합(overfitting) 방지

**0.2인 이유**:
- 0.2-0.5가 일반적
- 너무 크면 학습 자체가 어려움
- MNIST는 쉬운 문제라 0.2로 충분

🔥 **만약 eval() 모드 안 쓰면?**
- 추론 때도 Dropout 작동
- 같은 입력에 매번 다른 출력
- 프로덕션 환경에서 재앙

---

### Line 45: optimizer.zero_grad()

```python
optimizer.zero_grad()
```

**무엇**: 이전 배치의 gradient를 0으로 초기화

**왜 필요?**:
- PyTorch는 기본적으로 gradient를 누적함
- 안 지우면 이전 배치 gradient + 현재 배치 gradient
- 결과: 학습 완전히 망가짐

🔥 **만약 삭제하면?**
- 첫 배치: 정상
- 두 번째 배치부터: gradient 누적 시작
- Loss가 튀고 발산
- **디버깅 난이도**: ⭐⭐⭐⭐ (loss 그래프만 보면 원인 파악 어려움)

---

### Line 48: loss.backward()

```python
loss.backward()
```

**무엇**: 역전파로 모든 파라미터의 gradient 계산

**왜 이렇게?**:
- PyTorch autograd 엔진이 자동으로 미분 계산
- 수동으로 gradient 계산할 필요 없음

**내부 동작**:
1. 계산 그래프를 거슬러 올라감
2. Chain rule로 각 파라미터의 gradient 계산
3. `.grad` 속성에 저장

📜 **계보**: Autograd (자동 미분)
- PyTorch/TensorFlow의 핵심 기술

---

## 퀴즈: 이해했는지 확인

**Q1. DataLoader의 num_workers를 0으로 하면?**
- a) 에러 발생
- b) 학습 불가능
- c) 느려지지만 작동함 ✅
- d) 결과가 달라짐

**해설**: num_workers=0은 메인 프로세스에서 데이터 로딩. 느리지만 문제없이 작동합니다.

---

**Q2. model.eval()을 빼먹으면 어떤 문제?**

**답변**: Dropout과 BatchNorm이 학습 모드로 작동합니다. Dropout은 뉴런을 랜덤하게 끄고, BatchNorm은 현재 배치 통계를 사용해서, 같은 입력에 매번 다른 출력이 나옵니다.

---

**Q3. optimizer.zero_grad()와 loss.backward() 순서를 바꾸면?**

**답변**: 에러는 안 나지만 결과가 이상합니다. backward() 후에 zero_grad()하면 방금 계산한 gradient를 바로 지워버려서, optimizer.step()이 업데이트할 gradient가 없어집니다.

---

## 결론

이 예시는 AI Code Mentor가 단순히 "무엇"만 설명하는 것이 아니라, **"왜"** 그렇게 했는지, **안 하면 어떻게 망가지는지**까지 설명하는 방식을 보여줍니다.

복붙한 코드를 진짜 이해하고 싶다면, `/ai-code-mentor line-by-line` 명령으로 시작하세요!
