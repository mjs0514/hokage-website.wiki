[[Unity 초급 개념 정리]]

[[Unity 중급-1]]

# Unity 초급 개념 정리

## unity 인터페이스

![unity interface](https://docs.unity3d.com/kr/current/uploads/Main/Editor-Breakdown.jpg)
* 하이에라키 뷰(Hierarchy view)
   * 게임을 구성하는 요소들의 목록을 볼 수 있는 뷰
* 신 뷰(Scene view)
   * 게임을 구성하는 각 요소들의 모습과 배치상태를 볼 수 있는 
   * 하이에라키뷰에서 요소를 더블클릭하면, 신뷰에서 그 게임요소가 가운데 나오도록 화면이 이동
   * 게임 요소들의 배치상태를 변경할 수 있음
* 게임 뷰(Game view)
   * 신 뷰를 촬영해서 하나의 화면으로 보는 게임화면
* 인스팩터 뷰(Inspector view)
   * 게임의 구성요소들에 대한 자세한 정보 표시
* 프로젝터 뷰(Projector view)
   * 프로젝트를 구성하는 파일들을 표시
   * 윈도우 탐색기에서 보이는 파일과 같은 파일들을 표시
* 콘솔 뷰(Console vie)
   * 게임을 실행하면서 게임이 어떻게 실행되는지에 대한 로그를 확인할 수 있는 영역
* 툴바(Tool bar)
   * 왼쪽에는 씬 뷰와 그 안에 있는 오브젝트를 조작할 수 있는 기본 툴이 있음
   * 중앙에는 재생, 일시정지 및 스텝 컨트롤이 있습니다.
   * 오른쪽에 있는 버튼을 통해 Unity 클라우드 서비스 및 Unity 계정에 접근할 수 있음
   * 레이어 메뉴와 에디터 창의 대체 레이아웃을 제공하고 커스텀 레이아웃을 저장할 수 있는 에디터 레이아웃 메뉴가 있음

## GameObject란?
* 게임을 실행하면 나오는 게임을 구성하는 요소
* 만들면 계층 뷰에 표시됨
* Primitive Object로 큐브, 실린더, 스피어, 캡슐, 평면, 사각형 오브젝트를 기본 제공
* Primitive Object를 사용해서 placeholder역할을 하게 할 수 있다.

## 씬(Scene)네비게이션 및 게임 오브젝트 조작

### 씬 기즈모
![gizimo](https://docs.unity3d.com/kr/current/uploads/Main/Editor-SceneGizmo.png)
* x, y, z 축을 조정해서 씬의 각도를 조절할 수 있음
* 자세한 컨트롤은 실습으로 대체

### 게임 오브젝트 조작
![control of game object](https://docs.unity3d.com/kr/current/uploads/Main/Editor-MoveRotateScaleTransform.png)
* 좌상단 5개의 버튼의 단축키는 차례대로 Q(씬이동), W(오브젝트이동), E(회전), R(스케일)

## Script vs Class vs Component
### Script
* 프로젝트 뷰에 코딩할 수 있도록 하는 파일을 스크립트라고 부른다.
* 이것은 엄연하게 클래스라는 용어와는 다름

### Class
* 하나의 스크립트 파일에는 보통 하나의 클래스를 만듦
* 하지만 스크립트와 클래스는 동의어가 아님
* 하나의 스크립트 파일에 여러개의 클래스를 만들 수 있음

### Component
* 게임 오브젝트가 가질 수 있는 특성
* 하나의 게임 오브젝트는 여러개의 컴포넌트를 가질 수 있지만 같은 컴포넌트를 여러개 가질 수는 없음
* 클래스의 인스턴스라고 이해하면 됨

## 실습
### 씬 기즈모 및 핸드 툴 컨트롤 해보기
* Move(Scene), Orbit, Zoom
* Move(Object), Rotate, Scale

### 컴포넌트 추가 및 삭제
* 인스펙터 뷰를 통해 컴포넌트를 추가할 수 있다.
* 유니티 물리 엔진에서 기본으로 제공하는 Rigidbody 라는 컴포넌트를 추가하게 되면 중력을 가지게 됨(실습)
* 이러한 컴포넌트는 스크립트 파일을 통해서 생성할 수 있음

### 스크립트 적용해보기
* C# script로 Ball을 만들고 Start, Update 메소드 작성 후 테스트
* 떨어지는 거리만큼 포지션을 로그에 찍는 코드 작성하기