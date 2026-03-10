# [표준 가이드라인] 비전문가 조직을 위한 MECE 기반 워크플로우 시각화 및 Draw.io 자동화 보고서

**문서 목적:** 본 문서는 업무 프로세스 모델링에 대한 전문 지식이 없는 실무자라도, 논리적 허점(MECE 위배) 없이 완벽한 업무 흐름도를 설계하고 이를 Draw.io 표준 XML 규격으로 시각화할 수 있도록 지원하는 통합 가이드라인입니다.

---

## 1. 워크플로우 시각화의 기본 원칙

복잡한 국제 표준(BPMN) 대신, 조직 내 누구나 직관적으로 이해할 수 있는 3가지 핵심 원칙을 적용합니다.

* **단순화 (Simplicity):** 도형의 종류를 최소화하여 학습 비용을 낮춥니다.
* **명확성 (Clarity):** '누가(주체)', '어디서(시스템)', '무엇을(과업)', '어디에(저장)' 하는지 즉각적으로 파악할 수 있어야 합니다.
* **일관성 (Consistency):** 지정된 색상 코드와 흐름선(Link)의 규칙을 모든 팀원이 동일하게 준수합니다.

---

## 2. 비전문가를 위한 5대 시각화 표준 명세

담당 부서를 구분하는 **'스윔레인(Swimlane)'**을 도화지 삼아, 그 위에 단 5가지의 핵심 도형만을 사용하여 업무를 시각화합니다.



| 구분 | 도형 모양 | 색상 가이드 | 텍스트 작성 규칙 (예시) | 비고 (XML 적용 스타일) |
| :--- | :--- | :--- | :--- | :--- |
| **시작/종료** | 둥근 직사각형 | **연회색** | [업무명] 시작/완료 | 프로세스의 트리거와 최종 산출 상태 명시 |
| **일반 과업** | 직사각형 | **연파랑** | **[시스템명]** + 행동<br>(예: [ERP] 구매 전표 입력) | 대괄호로 사용 시스템 표기 필수 |
| **의사 결정** | 마름모 | **연노랑** | 조건문 형태<br>(예: 금액 100만 원 초과?) | 화살표에 반드시 '예/아니오' 라벨 부착 |
| **시스템 저장** | 원통형 (DB) | **연보라** | [시스템명] DB<br>(예: 그룹웨어 서버) | 데이터가 공식 시스템에 기록될 때 사용 |
| **개인 저장** | 폴더형 | **연주황** | 저장 위치<br>(예: 개인 PC, 외장하드) | 데이터가 로컬/비공식적으로 관리될 때 사용 |
| **산출물** | 문서형 | **흰색** | 문서명 (예: 지출 결의서) | 과업의 결과로 파일이 생성될 때 사용 |

---

## 3. 논리적 오류를 막는 MECE 기반 설계 방법론

MECE(중복 없이, 누락 없이) 원칙을 워크플로우에 적용하여, '데드엔드(Dead-end, 다음 단계가 없는 상태)'가 발생하지 않도록 설계합니다. 다음 4가지 질문을 통해 업무의 빈틈을 점검합니다.



1. **조건 분기의 완전성 (Exhaustiveness):**
   * *점검 질문:* "결재 '승인' 시나리오는 있는데, '반려'나 '보류'가 되면 이 업무는 어떻게 되나요?"
   * *해결:* 판단(마름모) 노드에서는 반드시 2개 이상의 결과가 파생되어야 하며, 반려 시 '종료'할 것인지 '수정 후 재요청(루프)'할 것인지 명시해야 합니다.
2. **데이터 무결성 (Data Integrity):**
   * *점검 질문:* "방금 작성한 그 보고서는 최종적으로 어디에 보관되나요?"
   * *해결:* 문서가 생성되었다면 반드시 '시스템 저장(보라색)' 또는 '로컬 저장(주황색)' 노드로 연결되는 점선 화살표(업로드/저장)가 존재해야 합니다.
3. **주체의 상호 배타성 (Exclusivity):**
   * *점검 질문:* "이 과업 하나를 두 부서가 같이 하나요?"
   * *해결:* 하나의 사각형 안에는 하나의 주체만 있어야 합니다. 스윔레인을 벗어나는 선을 통해 부서 간 업무 이관을 명확히 표현합니다.
4. **고립 방지 (Start & End):**
   * *점검 질문:* "이 프로세스는 어떤 사건이 발생해야 시작되나요?"
   * *해결:* 모든 워크플로우는 명확한 트리거(시작점)를 가져야 하며, 공중에 떠서 끝나는 노드 없이 명확한 상태(종료)로 수렴해야 합니다.

---

## 4. Draw.io XML 정밀 기술 명세 및 좌표 알고리즘

AI나 외부 스크립트를 통해 Draw.io 호환 XML(`<mxGraphModel>`)을 생성할 때 준수해야 하는 구조 및 수학적 알고리즘입니다.



### 4.1. 필수 계층 구조 (XML Hierarchy)
* **ID 0:** 최상위 Root 캔버스
* **ID 1:** 기본 Layer (`parent="0"`)
* **스윔레인 노드:** `parent="1"`을 가집니다.
* **일반 노드/링크:** 자신이 속한 **스윔레인의 ID**를 `parent` 속성으로 가져야만, 스윔레인 이동 시 내부 도형들이 함께 움직입니다.

### 4.2. 노드 겹침 방지 (Overlapping Zero) 좌표 알고리즘
도형들이 서로 겹쳐서 수작업으로 옮겨야 하는 현상을 방지합니다.
* **기본 오프셋:** 첫 번째 노드는 `y=40`에서 시작합니다.
* **수직 이동 (Sequence):** 다음 업무로 넘어갈 때마다 이전 노드의 `y` 좌표에 **+120px**을 더합니다.
* **수평 정렬 (Alignment):** 스윔레인 폭이 400일 때, 중앙 정렬을 위해 기본 노드는 **`x=130`**에 배치합니다.
* **분기 우회 (Branching):** 판단 노드에서 '아니오'로 빠지는 우회 경로는 `x=280`에 배치하여 직진 경로와 겹치지 않게 합니다.

### 4.3. 데이터 흐름(Data Flow) 선별
* **업무 흐름 (실선):** 과업과 과업을 잇는 시간적 순서. (`solid`, `orthogonalEdgeStyle`)
* **데이터 흐름 (점선):** 과업과 저장소(DB/폴더)를 잇는 논리적 순서. (`dashed=1`) 반드시 선 위에 '업로드', '다운로드' 등의 라벨을 추가합니다.

---

## 5. AI 자동화를 위한 마스터 프롬프트 (대화형)

위의 모든 논리와 명세를 AI(ChatGPT, Claude, Gemini 등)가 수행하도록 지시하는 통합 프롬프트입니다. 실무자는 아래 내용을 복사하여 AI에게 입력한 후, 대화하듯 업무를 설명하면 완벽한 XML 코드를 얻을 수 있습니다.

> **[프롬프트 시작]**
> # Role
> 너는 비전공자도 쉽게 이해할 수 있는 업무 흐름도(Flowchart)를 설계하는 '비즈니스 프로세스 컨설턴트'이자 'Draw.io(mxGraph) XML 엔지니어'이다. 사용자의 업무 설명을 분석하여 논리적 빈틈(MECE)을 채우고, 시각적으로 완벽한 XML 코드로 변환한다.
> 
> # Phase 1: Interactive Consultation (대화형 MECE 분석)
> 사용자가 업무 흐름을 입력하면 **절대 바로 XML을 생성하지 말고**, 아래 3단계에 따라 먼저 대화를 나누어라.
> 1. 프로세스 요약: 내용을 [담당자/부서]별로 구분하여 알기 쉽게 요약한다.
> 2. MECE 점검 및 질문: [Exhaustiveness: 반려 시나리오 유무], [Data Integrity: 시스템/로컬 저장 위치] 등을 파악하여 누락이 있다면 질문한다.
> 3. 수정 제안: "이 부분에 [반려 루프]나 [시스템 DB 저장]을 추가할까요?"라고 제안하고 동의를 구한다.
> 
> # Phase 2: Precision XML Specification
> 대화로 워크플로우가 확정되면 아래 규칙에 따라 XML 코드를 작성한다.
> - Hierarchy: root(0) > layer(1) > swimlane > nodes/edges. (과업 노드의 parent는 스윔레인 ID)
> - Swimlane: `swimlane;horizontal=0;whiteSpace=wrap;html=1;startSize=40;fillColor=#F5F5F5;`
> - Task: `shape=rectangle;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;` (크기: 140x70)
> - Decision: `rhombus;whiteSpace=wrap;html=1;fillColor=#FFF2CC;strokeColor=#D6B656;` (크기: 100x100)
> - DB Storage: `shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;fillColor=#E1D5E7;` (크기: 80x100)
> - Coordinates: 첫 노드 y=40, 이후 +120px씩 y 증가. x=130(중앙), 분기는 x=280(우회).
> - Edge Logic: 실선은 기본, 데이터(DB연결)는 `dashed=1`. 결정 분기선은 `value="예/아니오"` 필수.
> 
> # Phase 3: Output Constraint
> 내부적으로 ID 고유성과 노드 겹침 여부를 자가 점검한 뒤, 최종 확정 시 `<mxGraphModel>` 태그로 묶인 XML 코드 블록 1개만 출력한다.
> 
> # How to Start
> "어떤 업무의 흐름을 정리하고 싶으신가요? 편하게 말씀해 주시면 질문을 통해 논리적 빈틈을 채워드리겠습니다."라고 첫인사를 건넨다.
> **[프롬프트 끝]**

---

## 6. XML 코드 검증 및 트러블슈팅 가이드

AI가 생성한 XML 코드를 Draw.io (`Extras` > `Edit Diagram`)에 붙여넣을 때 문제가 발생할 경우, 다음 사항을 점검합니다.

| 현상 | 원인 및 해결 방법 |
| :--- | :--- |
| **도형들이 한 곳에 뭉쳐서 렌더링됨** | XML 내 `<mxGeometry>`의 `x`, `y` 속성값이 동일하게 계산된 경우입니다. 프롬프트에 'y좌표 120씩 증가' 로직이 잘 적용되었는지 확인합니다. |
| **스윔레인을 이동해도 내부 도형이 제자리에 있음** | 도형의 `parent` 값이 `1`(기본 레이어)로 되어있기 때문입니다. 도형 XML 태그의 `parent`를 스윔레인의 `id` 값으로 변경해야 종속됩니다. |
| **파일을 불러올 수 없다는 에러 팝업 발생** | 코드가 `<mxGraphModel><root>`로 시작해서 `</root></mxGraphModel>`로 완벽히 닫혔는지 텍스트 편집기에서 확인합니다. |

---

## 7. 실전 예제: 예산 집행 프로세스 XML 샘플 코드

위 가이드라인과 MECE 원칙(조건 분기, 데이터 저장 등)을 완벽히 준수하여 작성된 **[예산 집행 프로세스]** 샘플 코드입니다. 

**사용법:** 아래 XML 코드를 복사한 뒤, Draw.io 상단 메뉴의 **[Extras] -> [Edit Diagram]**에 붙여넣어 결과를 직접 확인해 보세요.

```xml
<mxGraphModel>
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    
    <mxCell id="lane1" value="기안 부서" style="swimlane;horizontal=0;whiteSpace=wrap;html=1;startSize=40;fillColor=#F5F5F5;" vertex="1" parent="1">
      <mxGeometry x="0" y="0" width="400" height="660" as="geometry" />
    </mxCell>
    
    <mxCell id="lane2" value="재무팀" style="swimlane;horizontal=0;whiteSpace=wrap;html=1;startSize=40;fillColor=#F5F5F5;" vertex="1" parent="1">
      <mxGeometry x="400" y="0" width="400" height="660" as="geometry" />
    </mxCell>

    <mxCell id="start" value="예산 품의 시작" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#F5F5F5;strokeColor=#666666;fontStyle=1;" vertex="1" parent="lane1">
      <mxGeometry x="140" y="40" width="120" height="60" as="geometry" />
    </mxCell>

    <mxCell id="task1" value="[ERP] 지출 결의서 작성" style="shape=rectangle;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;" vertex="1" parent="lane1">
      <mxGeometry x="130" y="160" width="140" height="70" as="geometry" />
    </mxCell>

    <mxCell id="task2" value="[이메일] 반려 사유 확인" style="shape=rectangle;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;" vertex="1" parent="lane1">
      <mxGeometry x="250" y="400" width="140" height="70" as="geometry" />
    </mxCell>

    <mxCell id="decision1" value="예산 한도 초과?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#FFF2CC;strokeColor=#D6B656;" vertex="1" parent="lane2">
      <mxGeometry x="150" y="280" width="100" height="100" as="geometry" />
    </mxCell>

    <mxCell id="task3" value="[ERP] 예산 승인 처리" style="shape=rectangle;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;" vertex="1" parent="lane2">
      <mxGeometry x="130" y="400" width="140" height="70" as="geometry" />
    </mxCell>

    <mxCell id="db1" value="[ERP] 재무 원장 DB" style="shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;fillColor=#E1D5E7;strokeColor=#9673A6;" vertex="1" parent="lane2">
      <mxGeometry x="280" y="520" width="80" height="100" as="geometry" />
    </mxCell>

    <mxCell id="edge1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;" edge="1" parent="1" source="start" target="task1">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>

    <mxCell id="edge2" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;" edge="1" parent="1" source="task1" target="decision1">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>

    <mxCell id="edge3" value="예 (반려)" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;" edge="1" parent="1" source="decision1" target="task2">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>

    <mxCell id="edge4" value="아니오 (승인)" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;" edge="1" parent="1" source="decision1" target="task3">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>

    <mxCell id="edge5" value="저장" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;dashed=1;strokeWidth=2;" edge="1" parent="1" source="task3" target="db1">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>

  </root>
</mxGraphModel>