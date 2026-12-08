---
module:
  - LSM2106
lecture:
  - "9"
resources:
  - "[[LSM2106 L09 - Carbohydrate Metabolism.pdf]]"
links:
date: 2026-10-19
tags:
  - lsm
  - bc
status: true
aliases:
last reviewed:
---
$\require{mhchem}$
# 1. overview of respiration


## 1.1 respiration pathways

summary of aerobic, anaerobic, fermentation

|                             | aerobic           | anaerobic                                                         | fermentation (lactate + alcohol)                                              |
| --------------------------- | ----------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| oxygen needed?              | yes               | no                                                                | no                                                                            |
| ETC used?                   | yes               | yes                                                               | no                                                                            |
| final electron acceptor     | O$_2$ (→ H$_2$O)  | inorganic molecule other than O$_2$, eg. nitrate, sulfate, CO$_2$ | organic molecule:<br>pyruvate (lactate route)<br>acetaldehyde (alcohol route) |
| extra ATP beyond glycolysis | high              | low                                                               | none                                                                          |
| ATP per glucose             | 36 or 38          | -                                                                 | 2 (glycolysis only)                                                           |
| end products                | CO$_2$ and H$_2$O | depends on electron acceptor                                      | lactate, or ethanol + CO$_2$                                                  |
| used by                     | most eukaryotes   | prokaryotes in anaerobic habitats                                 | muscle cells, certain bacteria, yeast                                         |


## 1.2 summary of aerobic respiration

why aerobic respiration produces the most ATP
- O$_2$ is the strongest electron acceptor
- it releases the most energy when reduced


stages of aerobic respiration
1. glycolysis
2. acetyl-CoA formation
3. TCA
4. moving NADH inward via shuttle system
5. ETC

- alternative names for each stage

| stage                | alternative name                                                |
| -------------------- | --------------------------------------------------------------- |
| acetyl-CoA formation | “preparatory stage”<br>“transition reaction”                    |
| TCA                  | citric acid cycle<br>Krebs cycle                                |
| ETC                  | oxidative phosphorylation<br>electron transport phosphorylation |

### 1.2.1 aerobic respiration locations

outline of aerobic respiration locations

| stage                | eukaryotes                   | prokaryotes     | O$_2$ needed?        | input                      | output     |
| -------------------- | ---------------------------- | --------------- | -------------------- | -------------------------- | ---------- |
| glycolysis           | cytoplasm                    | cytoplasm       | no                   | glucose                    | pyruvate   |
| acetyl-CoA formation | mitochondrial matrix         | cytoplasm       | yes (but indirectly) | pyruvate                   | acetyl-CoA |
| TCA                  | mitochondrial matrix         | cytoplasm       | yes (but indirectly) | acetyl-CoA                 | NADH       |
| ETC                  | inner mitochondrial membrane | plasma membrane | **yes**              | NADH, FADH$_2$, O$_2$, ADP | ATP, water |



### 1.2.2 aerobic respiration products

|          | glycolysis                        | pyruvate to acetyl-CoA  | TCA                     | ETC                              |
| -------- | --------------------------------- | ----------------------- | ----------------------- | -------------------------------- |
| input    | 1 glucose (6C)                    | 1 pyruvate (3C) + 1 CoA | 1 acetyl-CoA (2C)       | NADH, FADH$_2$                   |
| output   | 2 pyruvate (3C)                   | 1 acetyl-CoA (2C)       | cycle, see [[#2.3 TCA]] |                                  |
| ATP      | -2/+4 → +2*                       |                         | +1                      | see [[#2.6.1.1 full accounting]] |
| ADP      | +2/-4 → -2*                       |                         | -1                      |                                  |
| NADH     | +2                                | +1                      | +3                      | -2                               |
| NAD$^+$  | -2                                | -1                      | -3                      | +2                               |
| FADH$_2$ |                                   |                         | +1                      | -2                               |
| FAD      |                                   |                         | -1                      | +2                               |
| O$_2$    |                                   |                         |                         | -1                               |
| CO$_2$   |                                   | +1                      | +2                      |                                  |
| enzymes  | multiple, see [[#2.1 glycolysis]] | pyruvate dehydrogenase  | see [[#2.3 TCA]]        | ATP synthase                     |





# 2. aerobic respiration



## 2.1 glycolysis

overall reaction
$$
\ce{glucose + 2ADP + 2NAD+ + 2P_i -> 2pyruvate + 2ATP + 2NADH + 2H+}
$$

![[-biochem- metabolic processes 06-09-2026-15-45-39.png|300]]![[-biochem- metabolic processes 06-09-2026-15-46-00.png|300]]

stages of glycolysis
1. energy investment stage (step 1 - 5)
	- **2 ATP** molecules are used to activate 1 glucose molecule
	- the phosphorylation of glucose results in a higher energy, more reactive molecule

2. energy harvesting stage (step 6 - 10)
	- conversion to pyruvate molecules
	- 2 NADH formed → NADH is a high energy molecule that captures energy release in step 6 - 10
	- **4 ATP** molecules formed

- net ATP produced
	- 2 ATP

speed of glycolysis
- glycolysis is about **100 times** faster than ETC at producing ATP
- this matters if there is:
	1. **insufficient oxygen**
	2. no mitochrondria
- then, glycolysis is the only way to produce energy


products

|               | per glucose |
| ------------- | ----------- |
| pyruvate (3C) | +2          |
| ATP           | +2          |
| NADH          | +2          |


fate of pyruvate

| fate                                | type of respiration | occurs when                | organism              | link                          |
| ----------------------------------- | ------------------- | -------------------------- | --------------------- | ----------------------------- |
| acetyl-CoA formation                | aerobic             | O$_2$ is available         | **eurkaryotes**       | [[#2.2 acetyl-CoA formation]] |
| lactate fermentation                | fermentation        | O$_2$ is **not** available | **eukaryotes**        | [[#3.1 lactate fermentation]] |
| alcohol fermentation                | fermentation        | O$_2$ is **not** available | yeast                 | [[#3.2 alcohol fermentation]] |
| anaerobic pathway (**not covered**) | anaerobic           | O$_2$ is **not** available | anaerobic prokaryotes | -                             |




## 2.2 acetyl-CoA formation

this step only happens in aerobic conditions (ie. in the **presence of oxygen**)

acetyl-CoA formation
- entry of pyruvate into mitochondrial matrix
	- this step happens in the **mitochondrial matrix**
	- to get in, transport proteins let pyruvate through

- enzyme
	- **pyruvate dehydrogenase**

- overall reaction
	- steps 1 and 2 are an oxidative decarboxylation reaction

| step | what happens                                                                | carbons | product      |
| ---- | --------------------------------------------------------------------------- | ------- | ------------ |
| 1    | carboxyl group removed                                                      | 3 → 2   | CO$_2$       |
| 2    | the 2C intermediate is oxidised, NAD$^+$ accepts the electrons to form NADH | 2       | NADH + H$^+$ |
| 3    | coenzyme A is attached                                                      | 2       | acetyl-coA   |

$$
\ce{pyruvate + CoA + NAD+ -> CO2 + acetyl-CoA + NADH + H+}
$$




![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=7&rect=2,9,714,359|LSM2106 L9 - Carbohydrate Metabolism, p.7]]
![[-biochem- metabolic processes 06-09-2026-16-13-30.png]]


products

|            | per glucose | per pyruvate |
| ---------- | ----------- | ------------ |
| acetyl-CoA | +2          | +1           |
| CO$_2$     | +2          | +1           |
| NADH       | +2          | +1           |
| ATP        | 0           | 0            |

running total so far (per glucose)

| stage                | ATP | NADH | FADH$_2$ | CO$_2$ |
| -------------------- | --- | ---- | -------- | ------ |
| glycolysis           | 2   | 2    | 0        | 0      |
| acetyl-CoA formation | 0   | 2    | 0        | 2      |
| total                | 2   | 4    | 0        | 2      |



## 2.3 TCA

TCA
- mechanism of TCA
	- acetyl-CoA (2C) combines with oxaloacetate (4C), to form citrate (6C) → coenzyme A is released
	- the cycle removes 2 CO$_2$, which brings it down to a 4C molecule
![[-biochem- metabolic processes 06-09-2026-16-19-15.png|400]]

products

|          | per glucose | per cycle |
| -------- | ----------- | --------- |
| CO$_2$   | +4          | +2        |
| NADH     | +6          | +3        |
| FADH$_2$ | +2          | +1        |
| ATP      | +2          | +1        |

running total so far (per glucose)

| stage                | ATP | NADH | FADH$_2$ | CO$_2$ |
| -------------------- | --- | ---- | -------- | ------ |
| glycolysis           | 2   | 2    | 0        | 0      |
| acetyl-CoA formation | 0   | 2    | 0        | 2      |
| TCA                  | 2   | 6    | 2        | 4      |
| total                | 4   | 10   | 2        | 6      |



## 2.4 shuttle systems

function of a shuttle system
1. bring NADH from cytosol to matrix, see [[#2.4.1 structure of mitochondria]]
2. regenerate NAD$^+$ for glycolysis

why a shuttle system is necessary
- NADH cannot physically cross the inner membrane
- it needs to be in the inner membrane for ETC, see [[#2.4.1 malate-aspartate shuttle]]

how a shuttle system works
- a molecule takes electrons from NADH, converting it into NAD$^+$ in cytosol
- the molecule goes into the matrix
- the molecule transfers electrons onto NAD$^+$ in matrix to regenerate NADH

- note
	- NADH never physically crosses the inner membrane


### 2.4.1 structure of mitochondria

structure of mitochondria
- the structure consists of 4 layers, from outer to inner:
	1. outer membrane
	2. intermembrane space
	3. inner membrane
	4. matrix → where [[#2.2 acetyl-CoA formation]] and [[#2.3 TCA]] take place

- permeability of membranes

| membrane       | permeability                                                  |
| -------------- | ------------------------------------------------------------- |
| outer membrane | leaky for small molecules                                     |
| inner membrane | acts as a barrier, you need transport proteins to get past it |

- how pyruvate gets into the matrix
	- since [[#2.2 acetyl-CoA formation]] and [[#2.3 TCA]] take place in the matrix (the innermost layer), pyruvate has to have a way of getting into the matrix
	- outer membrane → it passes through without any transport proteins
	- inner membrane → there are **transport proteins for pyruvate** on the surface of the inner membrane

- why NADH has to be in the matrix
	- background
		- NADH is made in all 3 steps so far, [[#2.1 glycolysis]], [[#2.2 acetyl-CoA formation]], [[#2.3 TCA]]
		- while most of the NADH is made by TCA, which is already in the matrix, 
		- **some** NADH is made by glycolysis, and is **in the cytosol**

	- ETC machinery
		- the mitochondrial ETC machinery is embedded in the inner membrane
		- NADH binds to complex I
		- the binding site for complex I **faces the matrix**
		- as such, all NADH must be in the matrix

![[-biochem- carbohydrate metabolism 03-11-2026-23-52-14.png]]



![[-biochem- carbohydrate metabolism 03-11-2026-23-52-43.png]]


### 2.4.2 malate-aspartate shuttle

malate-aspartate shuttle
- mechanism

| step | location       | reaction                                                              | electrons are on...               |
| ---- | -------------- | --------------------------------------------------------------------- | --------------------------------- |
| 1    | cytosol        | oxaloacetate + NADH → malate + NAD$^+$                                | malate                            |
| 2    | inner membrane | **malate** crosses into matrix                                        | malate                            |
| 3    | matrix         | malate + NAD$^+$ → oxaloacetate + NADH                                | NADH (in the matrix)              |
| 4    | matrix         | oxaloacetate + glutamate→ aspartate + $\alpha$-ketoglutarate          | - (electrons stay behind on NADH) |
| 5    | inner membrane | **aspartate** crosses back into cytosol                               | -                                 |
| 6    | cytosol        | aspartate + $\alpha$-ketoglutarate → oxaloacetate + glutamate, repeat | -                                 |


- which molecules can cross the inner membrane
	- only **malate** and **aspartate**
	- there are antiporters (transporters that swap one molecule in, while moving another out) for both malate and aspartate

- why oxaloacetate is converted into aspartate in step 4
	- oxaloacetate cannot cross the inner membrane


### 2.4.3 glycerol-phosphate shuttle

glycerol-phosphate shuttle
- mechanism

| step | location       | reaction                                                                       | electrons are on...  |
| ---- | -------------- | ------------------------------------------------------------------------------ | -------------------- |
| 1    | cytosol        | dihydroxyacetone phosphate + NADH + H$^+$ → **glycerol 3-phosphate** + NAD$^+$ | glyercol 3-phosphate |
| 2    | inner membrane | **glycerol 3-phosphate** → dihydroxyacetone phosphate <br>FAD → FADH$_2$       | FADH$_2$             |
| 3    | inner membrane | FADH$_2$ passes electrons to ETC                                               | ETC                  |
| 4    | cytosol        | dihydroxyacetone phosphate is reused                                           | -                    |

- link to [[#2.1 glycolysis]]
	- dihydroxyacetone phosphate is a molecule made in glycolysis

- enzyme used
	- steps 1 and 2 use an enzyme called **glycerol 3-phosphate dehydrogenase**
	- one in cytosol and another in inner membrane

	- how step 2 occurs in the inner membrane
		- glycerol 3-phosphate dehydrogenase is embedded in the inner membrane
		- the active site faces the intermembrane space

- net result
	- NADH → FADH$_2$, which is a **lower energy carrier**, so each glycolytic NADH only gives 2 ATP
	- the conversion is **less efficient**, and the energy not captured as ATP is released as heat
		- this is useful for infants, as it helps keep them warm

- main differences with [[#2.4.1 malate-aspartate shuttle]]
	1. the glycerol-phosphate shuttle never crosses the inner membrane
	2. electrons are deposited on FAD instead of NAD$^+$


### 2.4.4 comparison of shuttles


|                                             | malate-aspartate         | glycerol-phosphate                                  |
| ------------------------------------------- | ------------------------ | --------------------------------------------------- |
| status                                      | principle mechanism      | secondary mechanism                                 |
| where                                       | adults                   | brown adipose tissue in infants                     |
| cytoplasmic acceptor of electrons from NADH | oxaloacetate (→ malate)  | dihydroxyacetone phosphate (→ glycerol 3-phosphate) |
| carrier that crosses or hands over          | malate in, aspartate out | glycerol 3-phosphate (at inner membrane)            |
| electrons arrive as                         | **NADH**                 | **FADH$_2$**                                        |
| ATP per glycolytic NADH                     | 3                        | 2                                                   |
| ATP per glycolysis’ 2 NADH                  | 6                        | 4                                                   |
| total ATP per glucose                       | 38                       | 36                                                  |
| benefit                                     | maximum ATP              | extra heat                                          |



## 2.5 ETC

ETC
- what is it 
	- a series of **electron-carrier proteins** located in the **inner membrane**
	- the electron-carrier proteins are **integral multiprotein complexes** (ie. large protein groups embedded in the membrane), see [[-bc- lipids#3.3 integral membrane proteins]]


### 2.5.1 movement of electrons

movement of electrons
- NADH and FADH$_2$ release their **high energy electrons** into the chain
- the electrons pass successively from one protein to the next, losing a **small amount of energy at each step**
- at the end, O$_2$ accepts electrons and combines with H$^+$ to form water

- route, for NADH and FADH$_2$ respectively
	- FADH$_2$ skips complex I
	- both routes join at Q

| electrons from | route                                                                |
| -------------- | -------------------------------------------------------------------- |
| NADH           | complex I → Q → complex III → cytochrome c → complex IV → O$_2$      |
| FADH$_2$       | **complex II** → Q → complex III → cytochrome c → complex IV → O$_2$ |

 - why O$_2$ matters
	- you need O$_2$ to collect the electrons at the end
	- this is the only step in carbohydrate metabolism where O$_2$ is **directly required**

- reduction of O$_2$
$$
\ce{O2 + 4H+ + 4e- -> 2H2O}
$$
![[-biochem- carbohydrate metabolism 03-11-2026-23-52-43.png]]


### 2.5.2 proton gradient

proton gradient
- building the gradient
	- energy released by electrons is used by complexes I, III, IV to pump out H$^+$
	- H$^+$ is pumped from the **matrix** to the **intermembrane space**

- proton concentrations in mitochondria

| side                | \[H$^+$] | pH     |
| ------------------- | -------- | ------ |
| intermembrane space | high     | lower  |
| matrix              | low      | higher |
- how the gradient is used
	- H$^+$ flows back down the gradient, from the **intermembrane space** into the **matrix**
	- the only route is through **ATP synthase**
	- the flow of H$^+$ through ATP synthase is what drives **ATP synthesis**

functions of complexes
1. pass electrons along ETC
	- each complex accepts an electron from the previous carrier and hands them to the next
	- electrons are moving to a lower energy position, and energy is released

2. pumping out protons
	- the complex uses the released energy to pump out H$^+$
	- however, **not every** complex pumps out protons (ie. complex II and complex V, which is ATP synthase)





### 2.5.3 ATP synthase

ATP synthase
- structure of ATP synthase

| part            | location                           | function                                                      |
| --------------- | ---------------------------------- | ------------------------------------------------------------- |
| F$_0$ pore      | embedded in the **inner membrane** | channel that H$^+$ flows through; **rotates** as H$^+$ passes |
| central stalk   | links F$_0$ to F$_1$               | rotates with F$_0$                                            |
| F$_1$ headpiece | sticks into the **matrix**         | contains **3 catalytic sites** where **ATP is synthesised**   |


- how rotation makes ATP
	1. H$^+$ flow induces rotation in the F$_0$ subunit and the central stalk (like water turning a turbine)

	2. the turning stalk **changes the conformation** at the F$_1$ catalytic sites
		- 120$^{\text{o}}$ at a time, see diagram

		- the F$_1$ headpiece has 3 catalytic sites where ATP is made, and:
			- all 3 catalytic sites are **identical**
			- each site can take on 1 of 3 conformations
			- each conformation has a **specific function**

		- functions of each conformation

| shape   | function                                     |
| ------- | -------------------------------------------- |
| shape 1 | grabs ADP and phosphate from the matrix      |
| shape 2 | squeezes ADP and phosphate together into ATP |
| shape 3 | lets go of the finished ATP                  |

- full rotation of F$_1$ headpiece
	- one full rotation produces **3 ATP**	- 1 for each catalytic site

- overall equation
$$
\ce{ADP + P_i + 4H+_{(\text{intermembrane})} -> ATP + H2O + 4H+_{\text{(matrix)}}}
$$



![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=15&rect=18,263,276,417|LSM2106 L9 - Carbohydrate Metabolism, p.15]]


![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=15&rect=323,267,652,385|LSM2106 L9 - Carbohydrate Metabolism, p.15]]







### 2.5.4 protons to ATP accounting

protons to ATP accounting
- from [[#2.5.2 proton gradient]], the function of complexes is to use energy from electrons to pump out H$^+$

- protons pumped per complex

| complex | H$^+$ pumped |
| ------- | ------------ |
| I       | 4            |
| II      | 0            |
| III     | 4            |
| IV      | 4            |
- from electron-carrier molecules to ATP

|                                                                      | NADH               | FADH$_2$      |
| -------------------------------------------------------------------- | ------------------ | ------------- |
| enters at                                                            | complex I          | complex II    |
| complexes that pump out H$^+$                                        | I + III + IV       | III + IV only |
| H$^+$ pumped out                                                     | 4 + 4 + 4 = **12** | 4 + 4 = **8** |
| H$^+$ needed per ATP (see overall equation, [[#2.5.3 ATP synthase]]) | 4                  | 4             |
| ATP made                                                             | 12 / 3 = **4**     | 8 / 4 = **2** |

explanation of why FADH$_2$ provides less energy than NADH
- specifically because complex II does not contribute to pumping out H$^+$ into the matrix
- this leads to less ATP per molecule of FADH$_2$



### 2.5.5 all half equations in ETC

half equations
$$
\ce{NADH -> NAD+ + H+ + 2e-}
$$
$$
\ce{FADH2 -> FAD + 2H+ + 2e-}
$$
$$
\ce{O2 + 4H+ + 4e- -> 2H2O}
$$
$$
\ce{ADP + P_i + 4H+_{(\text{intermembrane})} -> ATP + H2O + 4H+_{\text{(matrix)}}}
$$




## 2.6 energy yield and costs


### 2.6.1 total ATP per glucose


#### 2.6.1.1 full accounting


total ATP **per glucose**

| stage                | direct ATP | NADH | FADH$_2$ | ATP from the carriers at the chain                                       | stage total      |
| -------------------- | ---------- | ---- | -------- | ------------------------------------------------------------------------ | ---------------- |
| glycolysis           | 2          | 2    | 0        | **6** if malate-aspartate shuttle<br>**4** if glycerol-phosphate shuttle | 8 or 6           |
| acetyl-coA formation | 0          | 2    | 0        | 2 $\times$ 3 = **6**                                                     | 6                |
| TCA                  | 2          | 6    | 2        | (6 $\times$ 3) + (2 $\times$ 2) = **22**                                 | 24               |
| total                | 4          | 10   | 2        | 34 or 32                                                                 | **38** or **36** |


#### 2.6.1.2 aerobic respiration vs fermentation

comparison

|                          | aerobic repsiration | fermentation                  |
| ------------------------ | ------------------- | ----------------------------- |
| ATP per glucose          | 38 or 36            | 2                             |
| glucose broken down into | CO$_2$ + H$_2$O     | CO$_2$ + lactate (or ethanol) |

### 2.6.2 efficiency and heat loss

energy values for ATP

| value per ATP | explanation                                                   |
| ------------- | ------------------------------------------------------------- |
| 7.3 kcal/mol  | standard conditions                                           |
| 10 kcal/mol   | approximate value in a real cell, where concentrations differ |


efficiency

|                                         | energy per mole of glucose (kcal) |
| --------------------------------------- | --------------------------------- |
| total available from complete oxidation | 688                               |
| captured as ATP (38 ATP, 10 kcal each)  | 380                               |
| lost as heat                            | 308                               |
| efficiency                              | 308 / 688 $\approx$ 55% at best   |

where the heat goes
- the heat is what keeps the body warm
- each step in the energy conversion process loses some energy as heat


### 2.6.3 reactive oxygen species

ROS
- what is ROS
	- highly reactive forms of oxygen
	- they are generated by **oxidative phosphorylation** / [[#2.5 ETC]]

- normal reduction of O$_2$ in ETC
$$
\ce{O2 + 4H+ + 4e- -> 2H2O}
$$

- how ROS forms
	- O$_2$ gains e$^-$ one at a time instead of fully being reduced to H$_2$O
$$
\mathrm{O_2} \xrightarrow{e^-} \underset{\text{Superoxide}}{\mathrm{O_2^{\bullet-}}} \xrightarrow{e^-} \underset{\text{Peroxide}}{\mathrm{O_2^{2-}}}
$$
- ROS can cause:
	- DNA damage
	- cell death
	- ageing

- **superoxide dismutase** is the enzyme needed to remove them

- this is a side effect of using such a good electron acceptor
	- O$_2$ is a really good electron acceptor → this allows it to generate the most energy (when compared with anaerobic respiration)
	- because it such a good electron acceptor, it exerts a strong pull on electrons that allow for the formation of ROS




# 3. fermentation

summary of fermentation

|                            | explanation                                                   |
| -------------------------- | ------------------------------------------------------------- |
| purpose                    | regenerate NAD$^+$ so glycolysis can continue                 |
| extra ATP made?            | none                                                          |
| total ATP per gluose       | 2, all of which are from glycolysis                           |
| glucose fully broken down? | no, it never reaches CO$_2$ + H$_2$O                          |
| net NADH                   | 0 (2 NADH made in glycolysis are converted back to NAD$^+$)   |
| sustainable?               | no, product (lactic acid) buildup eventually stops glycolysis |


comparing lactate to alcohol fermentation

|                       | lactate                        | alcohol                                       |
| --------------------- | ------------------------------ | --------------------------------------------- |
| organisms             | muscle cells, certain bacteria | yeasts                                        |
| number of steps       | 1                              | 2                                             |
| enzymes               | lactate dehydrogenase          | pyruvate decarboxylase, alcohol dehydrogenase |
| electron acceptor     | pyruvate                       | acetaldehyde                                  |
| product (per glucose) | 2 lactate (3C)                 | 2 ethanol (2C) + 2 CO$_2$                     |
| net ATP per glucose   | 2                              | 2                                             |
| uses                  | yogurt, cheese                 | beer                                          |



## 3.1 lactate fermentation

lactate fermentation
- lactate fermentation occurs when there is **no oxygen after glycolysis**

- why lactate fermentation is necessary
	- cells can hold only a limited amount of NAD$^+$
	- glycolysis uses NAD$^+$ every time it runs
	- normally, in the presence of oxygen, ETC oxidises NADH to NAD$^+$
	- **without oxygen**, NADH piles up, NAD$^+$ runs out, which causes **glycolysis to stop**

- summary of lactate fermentation

|                   | description                       |
| ----------------- | --------------------------------- |
| enzyme            | **lactate dehydrogenase**         |
| cofactor          | NADH                              |
| electron acceptor | pyruvate (reduced)                |
| product           | L-lactate (acidic), **no CO$_2$** |
![[-biochem- metabolic processes 06-09-2026-17-13-04.png|400]]

- metabolism in the brain
	- the brain **cannot** use lactate fermentation, see [[#4.3 gluconeogenesis]]
	- fermentation gives only **2 ATP**, compared to the 36 or 38 aerobic respiration gives
	- the brain would quickly run out of ATP
	- lactic acid would quickly build up
	- this is why the brain is dependent on a **constant supply of oxygen**




## 3.2 alcohol fermentation

alcohol fermentation
- reaction mechanism
	- this is a two step reaction:

| step | reaction                                   | enzyme                 | what’s released or used              |
| ---- | ------------------------------------------ | ---------------------- | ------------------------------------ |
| 1    | pyruvate (3C) → acetaldehyde (2C) + CO$_2$ | pyruvate decarboxylase | CO$_2$ released                      |
| 2    | acetaldehyde (2C) → ethanol (2C)           | alcohol dehydrognase   | NADH + H$^+$ → NAD$^+$ (regenerated) |
- summary of alcohol fermentation

|                   | description                                   |
| ----------------- | --------------------------------------------- |
| enzyme            | pyruvate decarboxylase, alcohol dehydrogenase |
| cofactor          | NADH                                          |
| electron acceptor | acetaldehyde (in 2nd step, with NADH)         |
| products          | ethanol, **CO$_2$**                           |

![[-biochem- metabolic processes 06-09-2026-17-17-12.png]]




# 4. regulation of glucose levels

summary of each process

|            | glycogenesis (glycogen formation) | glycogenolysis (glycogen breakdown)                                             | gluconeogenesis                                 | Cori cycle                                                                                      |
| ---------- | --------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| what is it | stores excess glucose as glycogen | breaks down stored glycogen into glucose                                        | makes new glucose from non-carbohydrate sources | a loop between muscles and liver cells that recycle lactate into glucose, using gluconeogenesis |
| location   | liver and muscle                  | liver → supplies bloodstream<br>muscles → supply itself                         | mainly liver                                    | muscles and RBC → blood → liver → blood → muscles                                               |
| product    | glycogen                          | 1. glucose (liver → blood)<br>2. glucose 6-phosphate (muscles → own glycolysis) | glucose (for bloodstream)                       | glucose (for muscles)                                                                           |
| cost       | uses UTP, 1 per glucose added     | cheap, no ATP needed                                                            | expensive, 6 ATP per glucose                    | net loss of 4 ATP per cycle, paid by the liver                                                  |


scenario when each process occurs

| scenario                           | blood glucose level | main process                       |
| ---------------------------------- | ------------------- | ---------------------------------- |
| after a meal                       | high                | glycogenesis                       |
| between meals                      | falling             | glycogenolysis                     |
| exercise (moderate)                | -                   | glycogenolysis                     |
| exercise (intense)                 | -                   | muscle glycogenolysis + Cori cycle |
| recovery after exhaustive exercise | -                   | Cori cycle (for leftover lactate)  |
| prolonged fasting / starvation     | low                 | gluconeogenesis (main source)      |




## 4.1 glycogenesis

what is glycogenesis
- the process of synthesising glycogen
- occurs when there is excess glucose in the bloodstream

why glycogen is used to store glucose
- glycogen is **insoluble** and **compact**

- it stores a large amount of energy without
	1. upsetting the cell’s osmotic pressure (as it is insoluble)
	2. affecting blood glucose level

where glycogen is stored in the body
1. liver cells
2. muscle cells


### 4.1.1 mechanism of glycogenesis

mechanism
1. activating glucose as UDP-glucose
	- **uridine diphosphate glucose (UDP-glucose)** is the activated glucose donor
	- it is made by the enzyme **UDP-glucose pyrophosphorylase**
	- note: UTP refers to uridine triphosphate
$$
\ce{glucose 1-phosphate + UTP -> UDP-glucose + 2 P_i}
$$


![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=20&rect=495,284,701,428|LSM2106 L9 - Carbohydrate Metabolism, p.20]]



2. glycogenin starts the chain
	1. UDP-glucose + glycogenin
		- a glycosidic bond forms between C1 of the glucose in UDP-glucose and the hydroxyl oxygen of a **tyrosine in the protein glycogenin**
		- UDP is released

	2. glucosylation → glycogenin starts the chain
		- glycogenin then adds more glucose at C4 of the attached glucose
		- **UDP-glucose** as the donor each time
		- this repeats until a **short linear chain** of glucose is built
		- this short chain acts as the primer for the next step


![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=20&rect=463,13,708,200|LSM2106 L9 - Carbohydrate Metabolism, p.20]]



3. glycogen synthase elongates the chain
	- using the short primer that was built in step 2,
	- **glycogen synthase** catalyses the extension of the chains, 1 glucose at a time
	- using $\alpha$-1,4 glycosidic bonds
$$
\ce{glycogen_{\text{(n residues)}} + UDP-glucose -> glycogen_{\text{(n+1 residues)}} + UDP}
$$

4. branching enzymes add branches
	- **branching enzymes** transfer a segment from the end of the chain onto the C6 –OH of a glucose residue elsewhere
	- this creates a branch with an $\alpha$-1,6 glycosidic linkage



### 4.1.2 structure of glycogen

structure of glycogen
- glycogen is a branched polymer of glucose
	- for diagrams of glycosidic bonds, see [[-bc- carbohydrate derivatives#1.2.2 glycosidic bonds]]

| bond                    | location           | role            |
| ----------------------- | ------------------ | --------------- |
| $\alpha$-1,4 glycosidic | along the chains   | straight chains |
| $\alpha$-1,6 glycosidic | at branched points | branches        |

![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=17&rect=32,314,378,446|LSM2106 L9 - Carbohydrate Metabolism, p.17]]







## 4.2 glycogenolysis

what is glycogenolysis
- the breakdown of glycogen to release glucose into the bloodstream
- occurs when glucose levels in blood are low


### 4.2.1 mechanism of glycogenolysis

mechanism
1. **glycogen phosphorylase** cuts straight chains
	- glycogen phosphorylase cleaves $\alpha$-1,4 glycosidic bonds by phosphorolysis (splitting a bond using a phosphate)
	- this removes glucose one at a time from chains
$$
\ce{glycogen_{\text{(n residues)}} + phosphate -> glycogen_{\text{(n - 1 residues)}} + glucose 1-phosphate}{}
$$

	- **limit branch**
		- glycogen phosphorylase can only cut up to **4 residues** from a **$\alpha$-1,6 branch point**
		- the 4 residue stub left behind is known as the limit branch

	- why phosphorolysis and not hydrolysis
		- the glucose comes off already phosphorylated (as glucose 1-phosphate)
		- it can join glycolysis at step 1 (after a modification to convert it to glucose 6-phosphate)
		- this **saves 1 ATP per glucose**

![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=17&rect=492,323,637,429|LSM2106 L9 - Carbohydrate Metabolism, p.17]]



2. **debranching enzyme** clears the branches
	- the debranching enzyme has **2 independent active sites**, which work in sequence:

	- product of debranching enzyme
		- the product is **free glucose**, not glucose 1-phosphate

| order | active site              | function                                                                                                                                            | product                              |
| ----- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| 1     | transferase              | moves **3 of the 4** glucose residues from the limit branch onto the end of another chain                                                           | leaves 1 glucose at the branch point |
| 2     | $\alpha$-1,6 glucosidase | **hydrolyses** the $\alpha$-1,6 glycosidic bond holding the last glucose<br><br>the relocated chain can then be cut by glycogen phosphorylase again | **free glucose**                     |



3. fate of glucose 1-phosphate
	- **phosphoglucomutase** converts glucose 1-phosphate to glucose 6-phosphate
	- this reaction is reversible
$$
\ce{glucose 1-phosphate <=> glucose 6-phosphate}
$$
![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=18&rect=55,77,385,181|LSM2106 L9 - Carbohydrate Metabolism, p.18]]


4. fate of glucose 6-phosphate
	- there are 2 possible fates of glucose 6-phosphate

| fate                                                                                      | enzyme                | location     | purpose                                                                           |
| ----------------------------------------------------------------------------------------- | --------------------- | ------------ | --------------------------------------------------------------------------------- |
| enters glycolysis                                                                         | -                     | any cell     | make ATP **in that cell**                                                         |
| dephosphorylation to free glucose<br>(glucose 6-phosphate + H$_2$O → glucose + phosphate) | glucose 6-phosphatase | mainly liver | release glucose into the bloodstream, so **other cells can use it** in glycolysis |



### 4.2.2 products of glycogenolysis

products of glycogenolysis (steps 1 and 2)

| product             | amount        | from:                                        |
| ------------------- | ------------- | -------------------------------------------- |
| glucose 1-phosphate | major product | glycogen phosphorylase                       |
| glucose 6-phosphate | -             | phosphoglucomutase, from glucose 1-phosphate |
| free glucose        | minor product | debranching enzyme                           |



## 4.3 gluconeogenesis

gluconeogenesis
- what is gluconeogenesis
	- the de novo synthesis of glucose
	- a metabolic pathway that generates **new glucose** from **non-carbohydrate carbon sources**

| source                 | comes from           |
| ---------------------- | -------------------- |
| glucogenic amino acids | proteins             |
| glycerol               | lipids               |
| pyruvate               | glycolysis           |
| lactate                | lactate fermentation |
- why gluconeogenesis exists
	- it **maintains blood glucose** and prevents hypoglycaemia
	- this matters for the brain, which can only use glucose or ketone bodies as fuel

- mechanism
	- lipids, amino acids all go through their metabolic processes to converge at pyruvate
	- pyruvate is converted glucose
$$
\ce{2 ~ pyruvate -> glucose}
$$

- location
	- gluconeogenesis occurs mainly in the liver
	- kidney can also do it

- energy cost
	- 2 pyruvate → 1 glucose costs **6 ATP**
	- this is very energy costly, so the process **cannot last forever**

	- compared to glycolysis
		- glycolysis breaks down glucose into pyruvate, but only costs 2 ATP
		- but in gluconeogenesis, going from pyruvate to glucose costs 6 ATP
		- ie. to say, gluconeogenesis is not simply “glycolysis in reverse"


### 4.3.1 Cori cycle

Cori cycle
- what is the Cori cycle
	- a process that uses **lactate** made in muscle and RBC as a carbon source for gluconeogenesis in the liver


- mechanism

| step | location | reaction                                                                  | ATP |
| ---- | -------- | ------------------------------------------------------------------------- | --- |
| 1    | muscle   | glucose → 2 pyruvate (glycolysis)                                         | +2  |
| 2    | muscle   | 2 pyruvate → 2 lactate (lactate dehydrogenase, lactate fermentation)      | -   |
| 3    | blood    | lactate travels to liver                                                  | -   |
| 4    | liver    | 2 lactate → 2 pyruvate (lactate dehydrogenase in reverse, NAD$^+$ → NADH) | -   |
| 5    | liver    | 2 pyruvate → glucose (gluconeogenesis)                                    | -6  |
| 6    | blood    | glucose travels back to muscle                                            | -   |

- net energy cost
	- -4 ATP
	- the energy cost is **borne by the liver** → this gives the muscle time to keep running on glycolysis


![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=19&rect=173,10,519,242|LSM2106 L9 - Carbohydrate Metabolism, p.19]]



- when does the Cori cycle take effect?
	- the Cori cycle is a way of clearing lactate from muscles
	- it occurs during intense exercise, where there would be lactate buildup in muscles




# 5. convergence of protein and lipid metabolism


links to protein and lipid metabolism
- each fuel source enters carbohydrate metabolism pathways at different points

| fuel source                   | broken down into                                                                         | enters at                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------- |
| starch, complex carbohydrates | monosaccharides (glucose, fructose, galactose)                                           | glycolysis, via glucose 6-phosphate               |
| triglycerides                 | glycerol                                                                                 | glycolysis                                        |
|                               | fatty acids → acetyl-CoA                                                                 | TCA                                               |
| proteins                      | amino acids → pyruvate, acetyl-CoA, cycle intermediates<br><br>depends on the amino acid | acetyl-CoA formation<br>TCA (cycle intermediates) |

![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=21&rect=117,43,596,447|LSM2106 L9 - Carbohydrate Metabolism, p.21]]







# 6. disease conditions with carbohydrate metabolism


## 6.1 type I galactosaemia (lactose intolerance)


### 6.1.1 structure of galactose

structure of galactose
- galactose is a monosaccharide
- is a component of lactose
- for structure, see [[-bc- carbohydrate derivatives#1.2.3 common disaccharides]]

- comparison with glucose
	- the only difference is a change in configuration at C4
	- galactose is an epimer of glucose
![[-biochem- carbohydrate derivatives 19-10-2026-23-53-25.png]]

### 6.1.2 normal galactose pathway

normal galactose pathway

| step | reaction                                                                  | explanation                                                             | enzyme                                             |
| ---- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------- |
| 1    | galactose + ATP → galactose 1-phosphate                                   | activates galactose by adding a phosphate                               | galactokinase                                      |
| 2    | galactose 1-phosphate + UDP-glucose → glucose 1-phosphate + UDP-galactose | swaps the phosphate for a UDP                                           | **galactose 1-phosphate uridyltransferase** (GALT) |
| 3    | UDP-galactose → UDP-glucose                                               | converts galactose into glucose, by flipping 1 –OH group                | UDP-galactose epimerase                            |
| 4    | glucose 1-phosphate → glucose 6-phosphate                                 | so the glucose can enter glycolysis, same as in [[#4.2 glycogenolysis]] | phosphoglucomutase                                 |

- how step 2 and 3 work together
	- step 2 doesn’t make glucose directly → it loads a UDP on galactose
	- step 3 converts galactose on UDP into glucose, which **remakes UDP-glucose**
	- that UDP-glucose **goes back into step 2** to load the next galactose

- net result
$$
\ce{galactose -> glucose 6-phosphate}
$$
![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=22&rect=21,23,335,444|LSM2106 L9 - Carbohydrate Metabolism, p.22]]



### 6.1.3 pathophysiology of type I galactosaemia

pathophysiology of type I galactosaemia
- aetiology
	- it arises from the mutation of galactose 1-phosphate uridyltransferase (GALT)
	- the most common mutation is Q188R, a substitution of glutamine for arginine at position 188 → close to the active site of GALT

- moa
	- step 1 (galactokinase) continuously converts galactose to galactose 1-phosphate
	- without GALT to remove galactose 1-phosphate, it builds up in cells
	- the buildup of galactose 1-phosphate is toxic

- symptoms
	- vomiting and diarrhoea after drinking milk
	- liver damage

- treatment
	- lactose-free milk



## 6.2 hereditary fructose intolerance

normal fructose pathway

| step | reaction                                                           | explanation                                                           | enzyme                     |
| ---- | ------------------------------------------------------------------ | --------------------------------------------------------------------- | -------------------------- |
| 1    | fructose + ATP → fructose 1-phosphate + ADP                        | activates fructose by adding a phosphate                              | fructokinase               |
| 2    | fructose 1-phosphate → glyceraldehyde + dihydroxyacetone phosphate | splits the 6C sugar into 2x 3C pieces                                 | **aldolase B**             |
| 3a   | glyceraldehyde + ATP → glyceraldehyde 3-phosphate                  | adds a phosphate to glyceraldehyde, so it matches the other piece     | glyceraldehyde kinase      |
| 3b   | dihydroxyacetone phosphate → glyceraldehyde 3-phosphate            | rearranges dihydroxyacetone phosphate into glyceraldehyde 3-phosphate | triose phosphate isomerase |
- net result
$$
\ce{fructose + 2ATP-> glyceraldehyde 3-phosphate + 2 ADP}
$$

- fate of glyceraldehyde 3-phosphate
	- enters glycolysis at step 6, see [[#2.1 glycolysis]]

- parallels with glycolysis investment stage
	- both use 2 ATP
	- both reach the intermediate glyceraldehyde 3-phosphate


![[LSM2106 L09 - Carbohydrate Metabolism.pdf#page=23&rect=19,16,292,440|LSM2106 L9 - Carbohydrate Metabolism, p.23]]



pathophysiology of fructose intolerance
- aetiology
	- lack of aldolase B in the liver, small intestine, and kidney

- moa
	1. fructokinase (step 1) has no feedback inhibition
		- it keeps on rapidly converting fructose → fructose 1-phosphate
		- each time it does, it spends ATP
	
	2. without aldolase B, fructose 1-phosphate can’t be broken down
		- phosphate gets trapped in fructose 1-phosphate
	
	3. with phosphate trapped, the cell can’t remake ATP from ADP + phosphate
		- combined with the ATP spent in step 2, **ATP is depleted**

	4. loss of phosphate impairs glycogen breakdown
		- glycogen phosphorylase needs phosphate to cut glycogen, see [[#4.2 glycogenolysis]]
		- the liver can’t release glucose
		- this results in **severe hypoglycaemia**

- symptoms
	- hypoglycaemia
	- vomiting after eating fructose or sucrose (which is a disaccharide containing fructose)

- treatment
	- avoid fructose
