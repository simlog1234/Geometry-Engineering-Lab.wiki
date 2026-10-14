<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3D Engineering Study</h1><blockquote><p>C# / CAD 개발 경험을 기반으로<br><strong>3D Math → Computational Geometry → OpenCascade → Optimization → Nesting → AI</strong>를 단계적으로 학습한다.</p></blockquote><hr><h2>📚 전체 학습 구조</h2><pre><code class="language-text">3D-Engineering-Study/
│
├── README.md
│
├── 01-3D-Math/
│   ├── 01-Primitives/
│   │   └── Point2D.cs
│   │
│   ├── 02-Vector/
│   │   ├── Vector2D.cs
│   │   └── README.md
│   │
│   ├── 03-DotProduct/
│   ├── 04-CrossProduct/
│   ├── 05-CoordinateSystem/
│   └── 06-Transformation/
│
├── 02-Computational-Geometry/
│   ├── 01-Point/
│   ├── 02-Line/
│   ├── 03-Distance/
│   ├── 04-Projection/
│   ├── 05-Intersection/
│   ├── 06-Polygon/
│   ├── 07-BoundingBox/
│   └── 08-Collision/
│
├── 03-OpenCascade/
│   ├── 01-BasicGeometry/
│   ├── 02-Topology/
│   ├── 03-BRep/
│   └── 04-STEPAnalyzer/
│
├── 04-Optimization/
│   ├── 01-BruteForce/
│   ├── 02-Greedy/
│   ├── 03-Heuristic/
│   ├── 04-SimulatedAnnealing/
│   └── 05-GeneticAlgorithm/
│
├── 05-Nesting/
│   └── MiniNesting/
│
└── 06-AI/
    ├── 01-ML/
    └── 02-AI-Nesting/
</code></pre><hr><h1>🗺️ Learning Roadmap</h1><h2>01. 3D Math</h2><p><strong>목표:</strong> 3D 공간을 수학적으로 이해하고 표현한다.</p>
순서 | 주제 | 핵심 내용
-- | -- | --
01 | Primitives | 점(Point), 위치, 두 점 사이의 거리
02 | Vector | 방향, 크기, 점과 벡터의 관계
03 | Dot Product | 각도, 방향 비교, 수직
04 | Cross Product | 법선 벡터, 방향
05 | Coordinate System | Local / World Coordinate
06 | Transformation | 이동, 회전, 크기 변환

<h3>학습 흐름</h3><pre><code class="language-text">Brute Force
    ↓
Greedy
    ↓
Heuristic
    ↓
Local Search
    ↓
Simulated Annealing
    ↓
Genetic Algorithm
</code></pre><h3>핵심 개념</h3><ul><li><p>Objective</p></li><li><p>Constraint</p></li><li><p>Search Space</p></li><li><p>Candidate</p></li><li><p>Score</p></li><li><p>Local Optimum</p></li><li><p>Global Optimum</p></li></ul><hr><h1>05. Nesting</h1><p><strong>목표:</strong> 지금까지 공부한 Geometry와 Optimization을 실제 문제에 연결한다.</p><h2>Mini Nesting</h2><pre><code class="language-text">Pattern
   ↓
Rotation
   ↓
Candidate Position
   ↓
Collision Detection
   ↓
Score
   ↓
Optimization
   ↓
Best Position
</code></pre><h3>입력</h3><ul><li><p>Pattern</p></li><li><p>Sheet</p></li><li><p>Rotation</p></li><li><p>Position</p></li></ul><h3>제약조건</h3><ul><li><p>Pattern ↔ Pattern 충돌 금지</p></li><li><p>Pattern ↔ Sheet 외부 이탈 금지</p></li></ul><h3>목표</h3><ul><li><p>Material Efficiency ↑</p></li><li><p>Waste ↓</p></li><li><p>Overlap ↓</p></li><li><p>계산 시간 ↓</p></li></ul><hr><h1>06. AI</h1><p><strong>목표:</strong> AI를 Geometry / Optimization 문제를 해결하기 위한 도구로 활용한다.</p><h2>01. Machine Learning</h2><p>학습 내용:</p><ul><li><p>Feature</p></li><li><p>Label</p></li><li><p>Training</p></li><li><p>Validation</p></li><li><p>Prediction</p></li><li><p>Overfitting</p></li></ul><hr><h2>02. AI + Nesting</h2><h3>기본 구조</h3><pre><code class="language-text">Nesting Data
      ↓
Machine Learning
      ↓
Candidate Prediction
      ↓
Optimization
      ↓
Final Nesting
</code></pre><h3>예시 데이터</h3><pre><code class="language-text">Pattern Size
Pattern Shape
Rotation
Position
Density
Collision
Waste
Score
</code></pre><hr><h1>🧪 Study Rules</h1><h2>1. 학습 시간</h2><blockquote><p>하루 30~60분 / 주 3~4회</p></blockquote><p>많이 하는 것보다 <strong>꾸준히 하는 것</strong>을 우선한다.</p><hr><h2>2. 공부 방식</h2><pre><code class="language-text">개념 이해
   ↓
간단한 C# 구현
   ↓
결과 확인
   ↓
CAD와 연결
   ↓
README 기록
</code></pre><hr><h2>3. 프로젝트 크기</h2><p>작게 유지한다.</p><blockquote><p><strong>"완성된 프로그램을 만드는 것"보다 "하나의 개념을 직접 구현하는 것"을 우선한다.</strong></p></blockquote><p>예:</p><pre><code class="language-text">Vector
 └── VectorSample.cs

Dot Product
 └── DotProductSample.cs

Intersection
 └── SegmentIntersection.cs
</code></pre><hr><h2>4. AI 공부 원칙</h2><p>AI가 유행한다고 해서 모든 기술을 따라가지 않는다.</p><p>다음 질문을 먼저 한다.</p><blockquote><p><strong>"이 기술이 내가 해결하려는 CAD / Geometry / Optimization 문제에 필요한가?"</strong></p></blockquote><p>필요할 때 공부한다.</p><hr><h1>📅 Weekly Study Template</h1><p>각 주차의 학습 내용을 아래 형식으로 기록한다.</p><h2>Week XX — Topic</h2><h3>🎯 Goal</h3><p>이번 주에 이해해야 할 것:</p><ul><li><p>[ ]</p></li><li><p>[ ]</p></li><li><p>[ ]</p></li></ul><h3>📚 Study</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> 개념 학습</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> 참고 자료 확인</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> 예제 확인</p></li></ul><h3>💻 Code</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> C# 구현</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> 테스트</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> 결과 확인</p></li></ul><h3>🔗 CAD Connection</h3><blockquote><p>이 개념은 CAD에서 어디에 사용되는가?</p></blockquote><h3>💡 What I Learned</h3><blockquote></blockquote><h3>❓ Questions</h3><blockquote></blockquote><h3>📝 One Line Summary</h3><blockquote></blockquote><hr><h1>📊 Progress</h1><h2>01. 3D Math</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Primitives (Point)</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Vector</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Dot Product</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Cross Product</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Coordinate System</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Transformation</p></li></ul><h2>02. Computational Geometry</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Point</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Line</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Distance</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Projection</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Intersection</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Polygon</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Bounding Box</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Collision</p></li></ul><h2>03. OpenCascade</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Basic Geometry</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Topology</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> B-Rep</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> STEP Analyzer</p></li></ul><h2>04. Optimization</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Brute Force</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Greedy</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Heuristic</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Simulated Annealing</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Genetic Algorithm</p></li></ul><h2>05. Nesting</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Pattern</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Rotation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Collision Detection</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Candidate Position</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Score</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Optimization</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Mini Nesting Engine</p></li></ul><h2>06. AI</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Machine Learning</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Dataset</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Candidate Prediction</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> AI + Optimization</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> AI + Nesting</p></li></ul><hr><h1>🌱 Final Goal</h1><pre><code class="language-text">C#
 ↓
CAD Development
 ↓
3D Math
 ↓
Computational Geometry
 ↓
Algorithms
 ↓
Optimization
 ↓
Nesting
 ↓
AI
</code></pre><blockquote><p><strong>3D/CAD/Geometry 문제를 이해하고, 알고리즘과 최적화로 해결하며, 필요할 때 AI를 활용할 수 있는 Engineering Software Developer가 되는 것.</strong></p></blockquote><hr><h1>🔖 Reference</h1><h3>3D Mathematics</h3><ul><li><p>LearnOpenGL</p></li><li><p>Khan Academy</p></li></ul><h3>CAD / Geometry</h3><ul><li><p>Open CASCADE Technology Documentation</p></li></ul><h3>참고 키워드</h3><pre><code class="language-text">3D Vector
Dot Product
Cross Product
3D Transformation
Coordinate System
Computational Geometry
Polygon Intersection
Collision Detection
Separating Axis Theorem
Polygon Offset
Nesting Optimization
Computational Geometry
</code></pre></body></html><!--EndFragment-->
</body>
</html>