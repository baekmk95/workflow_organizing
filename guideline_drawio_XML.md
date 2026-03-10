# [가이드라인] 오류 없는 Draw.io XML 작성을 위한 상세 기술 명세서

**문서 목적:** 본 문서는 비전공자 및 실무자가 Draw.io(mxGraph) 환경에서 작동하는 플로우차트 XML 코드를 직접 작성하거나 AI를 통해 생성할 때, 도형 겹침이나 선 꼬임 등의 구조적 결함을 방지하기 위한 표준 작성 규칙을 정의합니다.

---

## 1. XML 필수 계층 구조 (Hierarchy)

Draw.io의 XML은 컴퓨터의 '폴더 구조'와 같습니다. 상위 요소 안에 하위 요소가 올바르게 종속(Parenting)되어야만 마우스로 드래그할 때 도형이 함께 움직입니다.

* **최상위 컨테이너:** 모든 코드는 반드시 `<mxGraphModel><root>`로 시작하여 `</root></mxGraphModel>`로 닫혀야 합니다.
* **ID 0 (캔버스):** `<mxCell id="0" />` (가장 밑바탕이 되는 배경입니다.)
* **ID 1 (기본 레이어):** `<mxCell id="1" parent="0" />` (모든 스윔레인이 올라가는 도화지입니다.)
* **스윔레인 (부서/담당자):** `parent="1"` 속성을 가집니다. (예: 구매팀, 재무팀)
* **내부 도형 및 선 (Node & Edge):** **[주의]** 반드시 자신이 속한 **스윔레인의 ID**를 `parent` 속성으로 가져야 합니다. 선(Edge)의 경우 보통 `parent="1"`을 부여하여 스윔레인 위를 자유롭게 오가게 합니다.

---

## 2. 노드(도형) 스타일 및 크기 표준

복잡한 코드를 외울 필요 없이, 아래의 'Style String'을 복사하여 속성값에 붙여넣기만 하면 표준 디자인이 적용됩니다.

| 구분 | 형태 | 권장 크기(W x H) | XML `style` 속성값 (복사하여 사용) |
| :--- | :--- | :--- | :--- |
| **스윔레인** | 세로 구획 | `400 x 자동` | `swimlane;horizontal=0;whiteSpace=wrap;html=1;startSize=40;fillColor=#F5F5F5;` |
| **시작/종료** | 둥근 직사각형 | `120 x 60` | `rounded=1;whiteSpace=wrap;html=1;fillColor=#F5F5F5;strokeColor=#666666;fontStyle=1;` |
| **일반 과업** | 직사각형 | `140 x 70` | `shape=rectangle;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;` |
| **판단 분기** | 마름모 | `100 x 100` | `rhombus;whiteSpace=wrap;html=1;fillColor=#FFF2CC;strokeColor=#D6B656;` |
| **시스템 DB** | 원통형 | `80 x 100` | `shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;fillColor=#E1D5E7;strokeColor=#9673A6;` |
| **개인/로컬** | 폴더 | `100 x 80` | `shape=folder;whiteSpace=wrap;html=1;tabWidth=40;tabHeight=20;tabPosition=left;fillColor=#FFE6CC;strokeColor=#D79B00;` |

---

## 3. 노드 겹침 방지를 위한 좌표(Geometry) 수학적 배치 규칙

도형이 겹치지 않고 보기 좋게 정렬되도록 `<mxGeometry>` 안의 `x, y` 좌표를 아래의 수식에 따라 엄격하게 계산합니다.

1. **Y축 (수직 흐름) 계산 법칙:**
   * 첫 번째 노드는 항상 `y=40`에서 시작합니다. (스윔레인 제목 영역 침범 방지)
   * 다음 단계로 내려갈 때마다 이전 노드의 y좌표에 **+120px**을 더합니다. (예: 40 ➔ 160 ➔ 280)
2. **X축 (수평 정렬) 계산 법칙:**
   * 스윔레인 너비가 400일 때, 도형을 한가운데 놓기 위해 기본 노드는 항상 **`x=130`**을 유지합니다.
3. **분기 우회 (Branching) 법칙:**
   * 판단(마름모) 노드에서 조건이 맞지 않아(아니오) 빠져나가는 노드는, 기존 직진 경로와 겹치지 않도록 **`x=280`**으로 우측 이동시켜 배치합니다.

---

## 4. 선 연결(Edge Routing) 및 경유지(Waypoint) 강제 규칙

선이 도형의 한가운데를 뚫고 지나가는 것을 막기 위해, 출입구(Port)와 경유지(Waypoint)를 반드시 명시해야 합니다.

### 4.1. 출입구(Port) 고정
`<mxCell>`의 `style` 속성에 출입 좌표(0~1 사이의 비율)를 추가합니다.
* **직진 (위 ➔ 아래):** `exitX=0.5;exitY=1;entryX=0.5;entryY=0;` (상하단 중앙 연결)
* **횡단 (좌 ➔ 우):** `exitX=1;exitY=0.5;entryX=0;entryY=0.5;` (측면 중앙 연결)

### 4.2. 반려/회귀 시 Waypoint 강제 할당 (핵심)
아래에서 위로 거슬러 올라가는 선(Loop)은 반드시 **도형 우측의 빈 공간을 경유**하도록 `<Array>` 태그로 절대 좌표를 지정합니다.

**[작성 예시: 반려되어 위로 올라가는 선]**
```xml
<mxCell id="edge_loop" value="반려" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;exitX=1;exitY=0.5;entryX=1;entryY=0.5;" edge="1" parent="1" source="task_fail" target="task_start">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="320" y="435" /> 
      <mxPoint x="320" y="195" /> 
    </Array>
  </mxGeometry>
</mxCell>
```

### 4.3. 데이터 이동 흐름 구분
데이터를 시스템에 저장하거나 불러올 때 사용하는 선은 속성에 **dashed=1;strokeWidth=2;**를 추가하여 점선으로 표현하고, 반드시 value="업로드" 또는 value="조회" 라벨을 붙여 일반 업무 흐름과 시각적으로 분리합니다.

---

## 5. 최종 점검(Self-Check) 체크리스트

XML 코드를 Draw.io 시스템에 붙여넣기 전에 다음 사항을 점검하십시오.
* [ ] <mxCell>의 모든 id 값이 중복 없이 고유합니까?
* [ ] 선(Edge)의 source와 target에 적힌 ID가 실제 존재하는 도형의 ID와 정확히 일치합니까?
* [ ] 마름모(의사결정)에서 나가는 선에 value="예" 또는 value="아니오" 값이 누락되지 않았습니까?
* [ ] 모든 도형 태그가 <mxCell ... > <mxGeometry ... /> </mxCell> 형태로 올바르게 닫혀 있습니까?