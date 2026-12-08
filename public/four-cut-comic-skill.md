---
name: elementary-4cut-value-comic
description: 초등학교 AI·에듀테크 핵심 가치(주도성, 합목적성, 포용성, 안전성, 투명성 등)를 설명하는 4컷 만화 시나리오를 작성하고, HTML/코드로 대사를 입히기 좋은 무텍스트·무말풍선 3D 애니메이션(한국 초등학교 교실 배경) 1장짜리 이미지 생성 프롬프트를 출력하는 스킬.
---

# 초등 핵심 가치 4컷 만화 & 이미지 프롬프트 생성 스킬

이 스킬은 사용자가 **만화의 핵심 가치(주제)와 약속 내용**만 바꾸어 입력하면, 매번 동일한 품질·화풍·구조로 **① 4컷 시나리오**와 **② 1장짜리 3D 애니메이션 이미지 생성 프롬프트**를 생성하기 위한 작업 지침서입니다.

---

## 1. 입력 변수 (사용자가 바꿔서 넣는 부분)

- **`{{VALUE_NAME}}`**: 핵심 가치 이름 (예: `주도성`, `합목적성`, `포용성`, `안전성`, `투명성`)
- **`{{PROMISES_OR_CONTEXT}}`**: 해당 가치의 핵심 약속 또는 근거 상황 (예: `디벗 검색 내용을 책/선생님께 확인하고 내 생각을 더해 정리하기`)
- **`{{CHARACTER_OVERRIDE}}`** *(선택)*: 주인공을 바꾸고 싶을 때만 입력 (미입력 시 기본 주인공 유지)

---

## 2. 4컷 시나리오 작성 규칙

1. **등장인물은 최대 2명 이내**로 제한합니다. (주인공 1명 + 조력자 1명: 선생님 또는 친구)
2. **주인공 외모는 반드시 1줄로 고정**합니다. (`머리 모양`, `옷`, `눈에 띄는 특징` 3요소 필수)
   - 기본 주인공 예시: *둥근 단발머리에 노란 별 머리핀을 꽂고, 보라색 후드티 가슴에 나침반 배지를 단 밝은 표정의 초등학생 '지우'*
3. **4컷 기승전결 고정 흐름**:
   - **1컷 (평소 상황)**: 교실에서 디벗(태블릿)이나 에듀테크를 자연스럽게 쓰기 시작하는 모습
   - **2컷 (약속을 어길 뻔함)**: 귀찮음, 유혹, 실수 등으로 해당 가치의 약속을 어길 뻔하는 위기 순간
   - **3컷 (깨달음 또는 도움)**: 스스로 멈칫하며 깨닫거나, 친구·선생님의 다정한 도움으로 올바른 방법을 떠올리는 모습
   - **4컷 (약속을 지킨 모습)**: 약속을 지켜 문제를 해결하고 뿌듯하게 웃는 모습
4. **출력 포맷 (컷마다 각 1줄)**:
   - **장면**: 그림 AI에게 전달하기 좋은 구체적 행동·표정·소품 중심의 한 줄
   - **대사**: 추후 웹 코드(오버레이)로 얹을 초등학생 눈높이의 짧은 한 줄

---

## 3. 이미지 생성 프롬프트 작성 규칙 (필수 제약)

프롬프트는 이미지 생성 모델의 이해도를 높이기 위해 **영문(English)**으로 작성하며, 아래 조건을 반드시 포함합니다.

1. **단일 이미지 2×2 레이아웃**:
   - 한 장의 정사각형(`1:1`) 또는 `4:3` 이미지 안에 **동일 크기의 4컷(2×2 격자)**을 배치 (`Panel 1: Top-Left`, `Panel 2: Top-Right`, `Panel 3: Bottom-Left`, `Panel 4: Bottom-Right`), 흰색 배경과 깔끔한 여백(white gutters)으로 구분.
2. **한국 초등학교 교실 분위기 + 3D 애니메이션 화풍**:
   - **화풍**: Pixar / Disney 3D animated film style (따뜻한 스튜디오 조명, 부드러운 피부 질감, 생생한 표정, 아기자기한 소품 디테일).
   - **한국 교실 디테일**: 원목·철제 프레임 초등 책걸상, 앞쪽 초록색 칠판, 마룻바닥, 큰 미닫이 창문과 따스한 아침 햇살, 책상 옆 고리에 걸린 책가방, 사복(후드티 등) 차림의 학생, 보호 케이스가 씌워진 학교용 태블릿(디벗). 일본 교복이나 서양식 사물함은 제외.
   - **초등 환경 반영**: 생성형 AI 채팅창보다는 검색·조사·학습 앱·백과사전·공책 등 초등학교 디벗 수업 상황에 맞게 묘사.
3. **완전 무텍스트 & 무말풍선 (Strict No-Text)**:
   - 이미지 안에 **한국어·영어 글자, 숫자, 컷 번호(1, 2, 3, 4), 말풍선, 생각 풍선, 캡션**이 절대 나오지 않도록 명시.
   - 태블릿 화면이나 공책 속 내용도 글씨가 아니라 **추상적인 도형·아이콘·그림**으로만 표현.
4. **코드 대사 오버레이용 공간 확보**:
   - 각 컷의 캐릭터와 주요 소품은 **상단~중앙 75% 영역**에 구도를 잡고, **하단 20~25%는 깔끔하고 단순한 여백(negative space)**으로 비워 두어 나중에 HTML/CSS로 대사 박스를 얹어도 얼굴이나 손이 가리지 않게 구성.

---

## 4. 재사용 프롬프트 마스터 템플릿

아래 템플릿의 `{{...}}` 부분만 새 시나리오에 맞춰 채워 사용하세요.

```text
A single 1:1 square sheet showing a 4-panel comic strip arranged in a clean 2x2 grid (Panel 1 top-left, Panel 2 top-right, Panel 3 bottom-left, Panel 4 bottom-right) separated by crisp white gutters and thin rounded frames on a pure white background.

Art style: High-end 3D animated film style inspired by Pixar and Disney, featuring warm cinematic sunlight, soft textures, expressive big eyes, gentle depth of field, and vibrant child-friendly colors.

Setting: An authentic South Korean elementary school classroom with light wooden desks and metal-frame chairs, a green chalkboard in the background, warm wooden flooring, large sunny windows, a school backpack hanging on the desk hook, and casual everyday Korean kids' clothes (no school uniforms, no Western lockers).

Consistent characters (strictly keep the exact same appearance across all 4 panels):
- Main character ({{PROTAGONIST_NAME}}): {{PROTAGONIST_APPEARANCE_EN}}
- Supporting character (if present): {{SUPPORT_APPEARANCE_EN}}

Composition & Overlay Space Rule: Frame all characters in the upper and middle 75% of each panel using medium-wide shots, leaving the bottom 22% of every panel clean, uncluttered, and quiet (soft desk front or floor negative space) so dialogue subtitles can be overlaid later in code.

Panels:
- Top-Left (Panel 1): {{PANEL_1_EN}}
- Top-Right (Panel 2): {{PANEL_2_EN}}
- Bottom-Left (Panel 3): {{PANEL_3_EN}}
- Bottom-Right (Panel 4): {{PANEL_4_EN}}

CRITICAL NEGATIVE CONSTRAINTS: Strictly NO text, NO letters, NO Korean or English words, NO numbers, NO panel numbers, NO speech bubbles, NO thought bubbles, NO captions, and NO watermarks anywhere in the image. Any screen or notebook details must only show simple abstract icons or colorful shapes with zero readable text.
```

---

## 5. 적용 예시: 〔주도성〕 완성본

### A. 4컷 시나리오
- **등장인물 (2명)**: 지우(주인공), 담임 선생님
- **주인공 외모**: 둥근 단발머리에 노란 별 머리핀을 꽂고, 보라색 후드티 가슴에 나침반 배지를 단 밝은 표정의 초등학생
- **1컷 (평소 상황)**
  - **장면**: 교실 책상에 앉은 지우가 디벗 태블릿으로 수업 자료를 검색하며 반짝이는 눈으로 화면을 보고 있다.
  - **대사**: "우와, 디벗으로 찾으니까 숙제 자료가 금방 나오네!"
- **2컷 (약속을 어길 뻔함)**
  - **장면**: 지우가 디벗 화면에 뜬 확인되지 않은 글을 책과 대조하지도 않고 공책에 그대로 베껴 적으려 연필을 든 채 망설인다.
  - **대사**: "다시 찾아보기 귀찮은데, 그냥 이 글 그대로 베껴 쓸까…?"
- **3컷 (선생님의 도움과 깨달음)**
  - **장면**: 책상 옆으로 다가온 안경 쓴 선생님이 과학 책을 펼쳐 짚어 주며 미소 짓고, 지우가 디벗과 책을 나란히 비교하며 고개를 끄덕인다.
  - **대사**: 선생님: "디벗에서 찾은 내용도 책으로 다시 확인하고, 네 생각을 더해 볼까?"
- **4컷 (약속을 지킨 모습)**
  - **장면**: 지우가 틀린 내용을 고쳐 쓰고 자신의 느낌까지 공책에 정리한 뒤, 디벗 옆에서 뿌듯하게 엄지를 척 들어 올린다.
  - **대사**: "사실 확인도 끝, 내 생각도 꾹! 생각하고 결정하는 주인은 바로 나야!"

### B. 이미지 생성 프롬프트 (복사용)

```text
A single 1:1 square sheet showing a 4-panel comic strip arranged in a clean 2x2 grid (Panel 1 top-left, Panel 2 top-right, Panel 3 bottom-left, Panel 4 bottom-right) separated by crisp white gutters and thin rounded frames on a pure white background.

Art style: High-end 3D animated film style inspired by Pixar and Disney, featuring warm cinematic sunlight, soft knit fabric textures, expressive big eyes, gentle depth of field, and vibrant child-friendly colors.

Setting: An authentic South Korean elementary school classroom with light wooden desks and metal-frame chairs, a green chalkboard softly visible in the background, warm wooden flooring, large sunny windows, a school backpack hanging on a desk hook, and casual everyday Korean kids' clothes (no school uniforms, no Western lockers).

Consistent characters (strictly keep the exact same appearance across all 4 panels):
- Main character (Jiwoo): A cheerful 10-year-old Korean elementary school girl with a round dark-brown bob haircut with bangs, a bright yellow star hairclip on the left side, wearing an oversized pastel purple hoodie with a small gold-and-blue compass pin badge on the chest.
- Supporting character (Teacher): A warm young Korean female elementary teacher with shoulder-length dark hair tied half-up, thin round glasses, wearing a cream knit cardigan over a light blue blouse.

Composition & Overlay Space Rule: Frame all characters in the upper and middle 75% of each panel using medium-wide shots, leaving the bottom 22% of every panel clean, uncluttered, and quiet (clean desk front or floor negative space) so dialogue text can be overlaid later in code without covering faces or hands.

Panels:
- Top-Left (Panel 1): Jiwoo sits happily at her wooden classroom desk in bright morning sunlight, looking down with sparkling curious eyes at a school tablet in a protective case showing colorful abstract picture cards.
- Top-Right (Panel 2): Jiwoo leans lazily over her desk holding a pencil poised above a blank open notebook, glancing temptedly at the tablet screen displaying a silly dubious icon (a tiny cartoon flying dog silhouette), about to copy straight from the screen with a hesitant, conflicted expression.
- Bottom-Left (Panel 3): The kind Korean teacher with glasses leans gently beside Jiwoo's desk, smiling warmly while opening a thick illustrated science book and pointing to a page next to the tablet; Jiwoo looks back and forth between the book and tablet, nodding with a bright "aha" realization.
- Bottom-Right (Panel 4): Jiwoo beams proudly at her desk beside the tablet and her open notebook now filled with colorful hand-drawn doodles and neat checkmarks, raising a cheerful thumbs-up with a confident, happy smile.

CRITICAL NEGATIVE CONSTRAINTS: Strictly NO text, NO letters, NO Korean or English words, NO numbers, NO panel numbers, NO speech bubbles, NO thought bubbles, NO captions, and NO watermarks anywhere in the image. Any tablet screens, chalkboards, books, or notebooks must contain only simple abstract icons, illustrations, or lines with zero readable characters.
```

---

## 6. 다른 핵심 가치로 바꿀 때의 작성 요청 예시

다음에는 아래처럼 주제만 바꾸어 요청하면 이 스킬 지침대로 바로 시나리오와 프롬프트가 생성됩니다.
- `"스킬 문서 기준으로 [합목적성] 4컷 만화 시나리오랑 이미지 프롬프트 써 줘"`
- `"스킬 문서 기준으로 [안전성] 4컷 만화 시나리오랑 이미지 프롬프트 써 줘"`
