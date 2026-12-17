# Mathematics



## Content

* [Algebra](algebra/)
* [Calculus](calculus/)
* Discrete Mathematics
* Linear Algebra
* [Statistics](statistics/)
* [Probability](probability/)







## Map 

```mermaid
flowchart LR

Math["Mathematics"]
Math --> LogicAndFoundations["Logic and Foundations"]
Math --> Algebra["Algebra"]
Math --> Calculus["Calculus"]
Math -->DiscreteMath["Discrete Mathematics"]

%% Logic and Foundations
LogicAndFoundations-->PhilosophicalAspects["Philosophical Aspects of Logic and Foundations"]
LogicAndFoundations-->MathematicalLogic["Mathematical Logic"]
LogicAndFoundations-->SetTheory["Set Theory"]
%% Algebra
Algebra-->ElementaryAlgebra["Elementary Algebra"]
Algebra-->AdvancedAlgebra["Advanced Algebra"]
%% Calculus
Calculus-->DifferentialCalculus["Differential Calculus"]
Calculus-->IntegralCalculus["Integral Calculus"]
Calculus-->DifferentialEquations["Differential Equations"]
%% Discrete Mathematics
DiscreteMath-->TheoryComputation["Theory of Computation"]

%% STYLES --------------------------------------------
classDef math fill:#2563eb,color:#fff,stroke:#1e40af,stroke-width:2px
classDef main-category fill:#7c3ded,color:#fff,stroke:#5b21b6,stroke-width:2px
classDef category fill:#f3f4f6,color:#111,stroke:#6b7280
classDef subcategory fill:#fef3c7,color:#92400e,stroke:#d97706,stroke-width:2px

class Math math
%% Math Branches ---------
class LogicAndFoundations,Algebra,Calculus,DiscreteMath main-category

%% Categories ----------------

%% Logic and Foundations 
class PhilosophicalAspects,MathematicalLogic,SetTheory category

%% Calculus
class IntegralCalculus,DifferentialEquations category

%% Subcategories --------

class Logic1 subcategory
```



## Tree diagram



```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView-beta
    algebra/
        README.md
	calculus/
		README.md
    README.md

```









# Tools

* [Markdown](https://github.com/rosa-lpz/software-tools/tree/main/markdown)
  * [Markdown - Latex](https://github.com/rosa-lpz/software-tools/tree/main/markdown/mathematics/mathematics)
  * [Mermaid](https://github.com/rosa-lpz/software-tools/tree/main/markdown/mathematics)
    * [Flow Charts](https://github.com/rosa-lpz/software-tools/tree/main/markdown/mermaid/flowcharts)
    * [Venn Diagrams](https://github.com/rosa-lpz/software-tools/tree/main/markdown/mermaid/venn-diagrams)





# References
* https://www.taskade.com/blog/ai-homework-helpers

* [Mathematics Subject Classification 2020 (MSC2020)](https://msc2020.org/)
* https://github.com/bvirrion/one-math-book
