# Diagram Syntax Reference

## Table of Contents
- [Flowchart](#flowchart)
- [State Diagram](#state-diagram)
- [Sequence Diagram](#sequence-diagram)
- [Class Diagram](#class-diagram)
- [ER Diagram](#er-diagram)
- [XY Chart](#xy-chart)

---

## Flowchart

**Prefix:** `graph TD` (top-down), `graph LR` (left-right), `graph BT`, `graph RL`
Also accepts `flowchart` keyword: `flowchart TD`, `flowchart LR`, etc.

### Node Shapes

```
graph TD
  A[Rectangle]
  B(Rounded)
  C{Diamond}
  D([Stadium])
  E((Circle))
  F[[Subroutine]]
  G(((Double Circle)))
  H{{Hexagon}}
  I[(Cylinder)]
  J>Asymmetric]
  K[/Trapezoid\]
  L[\Trapezoid-alt/]
```

### Edges

```
graph LR
  A --> B          %% Solid arrow
  A --- B          %% Solid line (no arrow)
  A -.-> B         %% Dotted arrow
  A -.- B          %% Dotted line
  A ==> B          %% Thick arrow
  A === B          %% Thick line
  A -->|label| B   %% Arrow with label
  A -- label --> B %% Label (alternate syntax)
  A --o B          %% Circle end
  A --x B          %% Cross end
  A o--o B         %% Both ends circle
  A <--> B         %% Bidirectional
```

### Subgraphs

```
graph TD
  subgraph Frontend
    direction LR
    A[React] --> B[Redux]
  end
  subgraph Backend
    C[API] --> D[DB]
  end
  Frontend --> Backend
```

### Styling

```
graph TD
  A[Node]:::myClass --> B

  classDef myClass fill:#6366f1,stroke:#4338ca,color:#fff
  class A,B myClass

  %% Inline style
  style A fill:#f0f,stroke:#333

  %% Edge style by index (0-based)
  linkStyle 0 stroke:#ff0000,stroke-width:2px
```

### Comments

```
%% This is a comment
```

---

## State Diagram

**Prefix:** `stateDiagram-v2`

```
stateDiagram-v2
  [*] --> Idle         %% Start pseudostate
  Idle --> Running : start
  Running --> Paused : pause
  Paused --> Running : resume
  Running --> [*]      %% End pseudostate

  %% Composite states
  state Running {
    [*] --> Processing
    Processing --> Done
  }

  %% Notes
  note right of Idle : Waiting for input

  %% Concurrency (parallel regions)
  state Fork <<fork>>
  state Join <<join>>
  Idle --> Fork
  Fork --> BranchA
  Fork --> BranchB
  BranchA --> Join
  BranchB --> Join
```

---

## Sequence Diagram

**Prefix:** `sequenceDiagram`

### Participants

```
sequenceDiagram
  participant A as Alice
  participant B as Bob
  actor U as User    %% Actor shape (stick figure)
```

### Message Arrows

```
sequenceDiagram
  A ->> B : Solid arrow (async)
  A -->> B : Dashed arrow (async response)
  A -> B : Solid line (no arrowhead)
  A --> B : Dashed line
  A -x B : Solid arrow with X (destroy)
  A --x B : Dashed arrow with X
  A -) B : Open arrowhead async
  A --) B : Dashed open arrowhead
```

### Activation

```
sequenceDiagram
  A ->> B : Request
  activate B
  B -->> A : Response
  deactivate B

  %% Shorthand with +/-
  A ->>+ B : Request
  B -->>- A : Response
```

### Control Flow Blocks

```
sequenceDiagram
  %% Loop
  loop Every 5 minutes
    A ->> B : Ping
  end

  %% Conditional
  alt Success
    B -->> A : 200 OK
  else Failure
    B -->> A : 500 Error
  end

  %% Optional
  opt User is logged in
    A ->> B : Personalized response
  end

  %% Parallel
  par Request A
    A ->> B : Call 1
  and Request B
    A ->> C : Call 2
  end
```

### Notes

```
sequenceDiagram
  note left of A : Note on left
  note right of B : Note on right
  note over A, B : Note spanning both
```

### Auto-numbering

```
sequenceDiagram
  autonumber
  A ->> B : First message (1)
  B -->> A : Reply (2)
```

---

## Class Diagram

**Prefix:** `classDiagram`

### Class Definition

```
classDiagram
  class Animal {
    +String name
    +int age
    -String secret
    #String protected
    ~String packageLevel
    +makeSound() void
    +move(distance int) bool
    +getName()$ String   %% $ = static
    +abstractMethod()* void  %% * = abstract
  }
```

### Visibility Markers

| Marker | Visibility |
|--------|-----------|
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package/internal |

### Relationships

```
classDiagram
  ClassA --|> ClassB        %% Inheritance (A extends B)
  ClassA --* ClassB         %% Composition
  ClassA --o ClassB         %% Aggregation
  ClassA --> ClassB         %% Association
  ClassA ..> ClassB         %% Dependency
  ClassA ..|> ClassB        %% Realization/implements
  ClassA -- ClassB          %% Link (solid)
  ClassA .. ClassB          %% Link (dashed)

  %% With labels and cardinality
  Customer "1" --> "0..*" Order : places
```

### Namespaces

```
classDiagram
  namespace Animals {
    class Dog
    class Cat
  }
  Dog --|> Animal
```

---

## ER Diagram

**Prefix:** `erDiagram`

### Basic Structure

```
erDiagram
  CUSTOMER {
    int id PK
    string name
    string email UK
    int address_id FK
  }

  ORDER {
    int id PK
    date created_at
    float total
    int customer_id FK
  }

  CUSTOMER ||--o{ ORDER : "places"
```

### Attribute Keys

| Marker | Meaning |
|--------|---------|
| `PK` | Primary Key |
| `FK` | Foreign Key |
| `UK` | Unique Key |

### Cardinality Notation (Crow's Foot)

| Symbol | Meaning |
|--------|---------|
| `\|o` | Zero or one |
| `\|\|` | Exactly one |
| `o{` | Zero or many |
| `\|{` | One or many |

```
erDiagram
  A ||--|| B   %% exactly one to exactly one
  A ||--o| B   %% exactly one to zero-or-one
  A ||--|{ B   %% exactly one to one-or-many
  A ||--o{ B   %% exactly one to zero-or-many
  A o|--o{ B   %% zero-or-one to zero-or-many
```

### Relationship Labels

```
erDiagram
  CUSTOMER ||--o{ ORDER : "places"
  ORDER ||--|{ LINE-ITEM : "contains"
  PRODUCT ||--o{ LINE-ITEM : "included in"
```

---

## XY Chart

**Prefix:** `xychart-beta`

### Bar Chart

```
xychart-beta
  title "Monthly Revenue"
  x-axis [Jan, Feb, Mar, Apr, May, Jun]
  y-axis "Revenue ($K)" 0 --> 100
  bar [42, 58, 71, 63, 89, 95]
```

### Line Chart

```
xychart-beta
  title "Temperature"
  x-axis [Mon, Tue, Wed, Thu, Fri]
  y-axis "Temp (°C)" 0 --> 35
  line [22, 25, 30, 28, 24]
```

### Mixed Bar + Line (multi-series)

```
xychart-beta
  title "Sales vs Target"
  x-axis ["Q1", "Q2", "Q3", "Q4"]
  y-axis 0 --> 500
  bar [220, 310, 280, 420]
  line [250, 300, 350, 400]
```

### Horizontal Orientation

```
xychart-beta horizontal
  title "Top Languages"
  x-axis [Python, JS, Java, Go, Rust]
  y-axis 0 --> 100
  bar [85, 80, 65, 55, 45]
```

### Numeric X-Axis

```
xychart-beta
  x-axis 2020 --> 2024
  y-axis 0 --> 1000
  line [300, 450, 600, 780, 950]
```

### Notes on XY Charts

- Multiple `bar` and `line` series are supported; they share a monochromatic color palette derived from `accent`
- Enable `interactive: true` in `RenderOptions` for hover tooltips
- Y-axis label is optional: `y-axis "Label" min --> max` or just `y-axis min --> max`
- Numeric ranges use `-->`: `y-axis 0 --> 100`
