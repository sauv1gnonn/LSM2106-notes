---
module:
  - LSM2106
lecture:
  - "8"
resources:
  - "[[LSM2106 L08 - Cellular Oxygenation.pdf]]"
links:
date: 2026-09-30
tags:
  - lsm
  - bc
status: true
aliases:
last reviewed:
---
$\require{mhchem}$
# 1. heme and hemeproteins

context of the lecture
- none of the amino acids we have can bind to oxygen on their own → and by extension, none of our proteins can bind to oxygen
- as such, proteins use iron (a transition metal) to store and release oxygen
- heme is the protein holder of iron that makes it biologically safe and useable


## 1.1 prosthetic groups

prosthetic groups
- a prosthetic group is a ==non-protein chemical component== that is ==tightly bound== to a protein
- the prosthetic group is required for the protein to function

- what does **”non-protein chemical component”** mean?
	- a prosthetic group is NOT made up of amino acids
	- it can consist of organic compounds

- what does **tightly bound** mean?
	- it can refer to covalent bonding, or any sort of non-covalent interaction strong enough to hold the prosthetic group in place over the lifespan of the protein
	- in the case of heme, heme is NOT covalently bonded to haemoglobin and myoglobin (see diagram in [[#1.3 binding of heme group]] for how heme is held in myoglobin/haemoglobin)

- comparison of prosthetic groups to other protein components

| term              | what is it?                                      | example                  | strength of binding              |
| ----------------- | ------------------------------------------------ | ------------------------ | -------------------------------- |
| cofactor          | a non-protein helper a protein needs to function | Zn$^{2+}$, heme, NAD$^+$ | tight, and effectively permanent |
| prosthetic groups | a cofactor that stays permanently attached       | heme in myoglobin        |                                  |
| coenzyme          | a cofactor that binds, reacts, then leaves       | NAD$^+$                  | loose, transient                 |



## 1.2 structure of heme and hemeproteins

heme and hemeproteins
- what are hemeproteins?
	- hemeproteins are a specialised group of proteins that contain heme as a tightly bound prosthetic group
	- examples:

| hemeprotein | function                          |
| ----------- | --------------------------------- |
| myoglobin   | stores oxygen in muscle           |
| haemoglobin | transports oxygen in blood        |
| cytochrome  | carries electrons in mitochondria |
| catalase    | breaks down H$_2$O$_2$            |


- what is heme? 
	- a prosthetic group (see [[#1.1 prosthetic groups]]

- chemical structure of heme
	- heme is composed of the following building blocks:

| structure         | what is it/what is added?                                      |
| ----------------- | -------------------------------------------------------------- |
| pyrrole           | a 5-membered ring, containing 4C and 1N                        |
| porphine          | 4 pyrroles joined in a circle                                  |
| protoporphyrin IX | side chains attached around the rim                            |
| heme              | Fe$^{2+}$ inserted in the central cavity, displacing 2 protons |

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=2&rect=72,15,665,291|LSM2106 L8 - Cellular Oxygenation, p.2]]



- further details
	1. **the ring is flat/planar and highly conjugated**
		- why this is important for oxygen binding:
			- the planarity creates a rigid platform with the four nitrogens pointing inward at the exact right distance for an iron atom
		
		- effect of the high degree of conjugation:
			- heme appears intensely coloured 
			- it is the reason blood is red
	
	2. **2 protons are released**
		- in protoporphyrin IX, the 4 N atoms carry 2 H atoms
		- when Fe$^{2+}$ enters, the 2 H atoms are kicked out
		
		- the macrocycle itself its negatively charged:
			- this neutralises the 2+ charge on Fe$^{2+}$
			- which helps hold it in place
	
	3. **the propionate sidechains are negatively charged at physiological pH**
		- the macrocycle sidechains are anchored on the hydrophilic exterior
		- the hydrophobic interior of the highly-conjugated macrocycle faces inwards
		- this keeps heme buried in the protein interior


![[LSM2106 L08 - Cellular Oxygenation.pdf#page=3&rect=145,17,854,339|LSM2106 L8 - Cellular Oxygenation, p.3]]



## 1.3 binding of heme group

binding of the heme group in hemeproteins
- geometry of coordinate bonding to Fe$^{2+}$
	- iron is a 6-coordinate metal centre with octahedral geometry
	- 8 ligands can form coordinate bonds to the metal centre

- bonding
	- 4 bonds on the same plane to the 4 N atoms of the porphyrin ring
	- 1 bond with His F8 (F subunit, 8th amino acid, histidine)
	- 1 bind with O$_2$

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=3&rect=158,26,568,342|LSM2106 L8 - Cellular Oxygenation, p.3]]


- different forms (oxidation states) of myoglobin
	- when iron is in +3 oxidation state, it can **no longer bind to** O$_2$

	- name of the heme group in different iron oxidation states
		- +2: heme
		- +3: hematin

| form of myoglobin             | oxidation state of iron       | 6th position occupied by      |
| ----------------------------- | ----------------------------- | ----------------------------- |
| oxymyoglobin                  | +2 (ferrous)                  | O$_2$                         |
| deoxymyoglobin                | +2 (ferrous)                  | vacant; but can bind to O$_2$ |
| metmyoglobin (ferrimyoglobin) | +3 (ferric, oxidised version) | H$_2$O                        |

- can heme itself bind to O$_2$ without myoglobin
	- yes

- in which case why do we need myoglobin?
	- protects the heme group (especially the iron atom) from oxidation
	- decrease affinity of heme for carbon monoxide (CO)



w# 2. myoglobin


## 2.1 function of myoglobin

function of myoglobin proteins
- myoglobin acts as a protein scaffold that modulates the function of heme
- the protein scaffold performs the following functions:
	1. protects the heme group (especially the iron atom) from oxidation
	2. decrease affinity of heme for carbon monoxide (CO)


### 2.1.1 affinity of CO for heme

affinity of CO for heme
- why is heme binding to CO dangerous?
	- in solution, free heme binds to CO 25,000 times better than O$_2$
	- once CO binds there, O$_2$ physically cannot bind there (ie. you cannot breathe, carbon monoxide poisoning)

- how does myoglobin reduce affinity of CO for heme
	- myoglobin reduces affinity of heme to CO by 100-fold compared to free heme
	- this is because His E7 provides the steric hindrance to force CO to tilt away from the preferred alignment
	- this causes affinity for CO to drop from **25,000x to 250x** the strength of O$_2$ binding

	- structure of CO-heme complex
		- without His E7, CO binds **perpendicular** to the planar heme
		- with His E7, CO binds at an angle to the planar heme
		- the way CO binds with His E7 present is similar to the way O$_2$ already binds to heme

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=6&rect=48,3,855,314|LSM2106 L8 - Cellular Oxygenation, p.6]]


### 2.1.2 stabilisation of heme by His E7

stabilisation of heme
- His E7 can stabilise oxymyoglobin (when heme is bound to O$_2$)

- resonance form of heme
	- when O$_2$ binds to Fe$^{2+}$, a resonance structure is formed
		- a superoxide ion is formed, O$_2 ⁻$
		- Fe$^{3+}$ is formed
	
	- in this state, if the superoxide ion is released, can lead to:
		1. iron will be left in a +3 oxidation state (hematin)
			- this state does not bind to oxygen
		
		2. the superoxide ion is a highly reactive oxygen species
			- will damage many biomolecules

- stabilisation of heme by His E7
	- His E7 forms a hydrogen bond to the superoxide ion
	- this ensures the superoxide ion does not leave the heme group

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=8&rect=17,17,952,460|LSM2106 L8 - Cellular Oxygenation, p.8]]



## 2.2 structure of myoglobin


| property            | explanation                                                     |
| ------------------- | --------------------------------------------------------------- |
| location            | muscle tissue                                                   |
| function            | oxygen storage                                                  |
| subunit composition | monomeric:<br>- 1 polypeptide<br>- 1 heme<br>- binds to 1 O$_2$ |
| secondary structure | almost entirely alpha helices<br>8 helices, lettered A - H      |
| tertiary structure  | “globin fold”<br>helices pack to enclose a hydrophobic pocket   |

### 2.2.1 conformational change in F subunit

oxygen binding alters myoglobin conformation
- without O$_2$
	- iron-porphyrin complex is dome-shaped
	- iron is jutting slightly above the plane of the heme group, in the direction of His F8

- with O$_2$
	- oxygen pulls the iron atom back towards the plane of the heme group
	- this induces a **conformational change** in helix F of myoglobin
	- the effect of this conformational change has different effects in myoglobin and haemoglobin

- effect on function of myoglobin

|             | conformational change of F helix                                        |
| ----------- | ----------------------------------------------------------------------- |
| myoglobin   | no effect on function                                                   |
| haemoglobin | effect on function, explored in [[#3.2.2 cooperativity in haemoglobin]] |


![[LSM2106 L08 - Cellular Oxygenation.pdf#page=10&rect=566,59,866,465|LSM2106 L8 - Cellular Oxygenation, p.10]]





# 3. haemoglobin



## 🟡
## 3.1 function of haemoglobin




## 3.2 structure of haemoglobin

structure of haemoglobin
- subunits
	- composed of two $\alpha$ and two $\beta$ subunits, for a total of 4 subunits
	- consists of $\alpha 1 \beta 1$ and $\alpha 2 \beta 2$ dimers

- heme groups
	- each subunit contains a heme group
	- total of 4 heme groups

### 3.2.1 tense and relaxed states

tense and relaxed state
- bonding interactions between dimers
	- haemoglobin can be divided into dimer 1 ($\alpha 1 \beta 1$) and dimer 2 ($\alpha 2 \beta 2$)
	- dimer 1 and dimer 2 have the following interactions between them:
		- **weak ionic bonds**
		- **hydrogen bonds**

- tense and relaxed states
	- these states apply to **individual subunits** of haemoglobin
		- as haemoglobin has 4 available subunits for binding,
		- we could say that 1 subunit is in T state, and 3 subunits are in R state

| state                                | oxygen bound?     | bonds between dimers?                            | favours O$_2$ binding? |
| ------------------------------------ | ----------------- | ------------------------------------------------ | ---------------------- |
| tense state (or taut state, T state) | deoxygenated form | yes, bonds between dimer 1 and dimer 2           | no                     |
| relaxed state (or R state)           | oxygenated form   | no, bonds between dimer 1 and dimer 2 are broken | yes                    |
![[LSM2106 L08 - Cellular Oxygenation.pdf#page=17&rect=83,13,744,297|LSM2106 L8 - Cellular Oxygenation, p.17]]


- why is the T state disfavourable for O$_2$ binding?
	- Fe$^{2+}$ is located above the porphyrin plane
	- it is harder for O$_2$ to reach and bind 
	- see diagram in [[#2.2.1 conformational change in F subunit]]

- why is the R state favourable for O$_2$ binding?
	- Fe$^{2+}$ is lowered to the porphyrin plane
	- easier for O$_2$ to reach and bind

- progressive transition of T to R states

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=18&rect=25,160,846,469|LSM2106 L8 - Cellular Oxygenation, p.18]]



### 3.2.2 cooperativity in haemoglobin

mechanism of cooperativity
- binding of O$_2$ to heme group brings Fe$^{2+}$ closer to the porphyrin plane
	- see [[#2.2.1 conformational change in F subunit]] for explanation

- conformational changes
	- His F8 is dragged closer to the porphyrin plane
	- this converts the subunit from a T to an R state, see [[#3.2.1 tense and relaxed states]]
	- the O$_2$ bound subunit in R state induces a conformational change to neighbouring subunits
	- this increases the binding affinity of the other subunits, **without** inducing a full conversion of T to R state

- increasing binding affinity of subunits
	- as more O$_2$ binds, subsequent binding of O$_2$ is more likely

- shifting equilibrium
	- oxygen binding shifts equilibrium towards **more oxygen binding**
	- oxygen dissociation shifts equilibrium towards **oxygen release**


![[LSM2106 L08 - Cellular Oxygenation.pdf#page=16&rect=52,69,916,411|LSM2106 L8 - Cellular Oxygenation, p.16]]



## 3.3 molecules affecting binding of oxygen

molecules affecting binding of oxygen to haemoglobin
1. protons
2. carbon dioxide
3. metabolite 2,3-bisphosphoglycerate (2,3-BPG)

see [[-bc- enzymes#4.2.3 allosteric regulation]] for effector/modulator

| molecule       | effector | mechanism                                                                                                                                    |
| -------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| protons        | negative | [[#3.3.1.1 Bohr effect]]                                                                                                                     |
| carbon dioxide | negative | 1. H$^+$, carbonic anhydrase, [[#3.3.1.1 Bohr effect]]<br>2. H$^+$, carbamate, [[#3.3.1.1 Bohr effect]]<br>3. ionic interaction of carbamate |
| 2,3-BPG        | negative | see [[#3.3.3.1 mechanism of 2,3-BPG]]                                                                                                        |


### 3.3.1 protons

effect of pH on oxygen dissociation curve
- increasing \[H⁺] causes oxygen to dissociate from haemoglobin
- it acts as a negative effector

- increase in pH causes:
	- oxygen to associate to haemoglobin
	- curve to shift to the left

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=22&rect=238,124,766,449|LSM2106 L8 - Cellular Oxygenation, p.22]]


#### 3.3.1.1 Bohr effect

mechanism (Bohr effect)
- His 146
	- His 146 sits on the outer surface of haemoglobin, exposed to blood plasma
	- in acidic conditions, the imidazole sidechain of His 146 is protonated

- Asp 94
	- Asp 94 is located next to His 146
	- Asp 94 has a negative charge due to its carboxylate sidechain
	- due to the positive charge on His 146, an ionic bond (salt bridge) is formed

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=23&rect=112,199,499,431|LSM2106 L8 - Cellular Oxygenation, p.23]]


- transition from T state to R state
	- when T goes to R, 
	- the ionic interaction between His 146 and Asp 94 is broken

- when \[H⁺] is high, 
	- His 146 is protonated
	- the equilibrium between T state and R state shifts left to favour the T state
	- oxygen is released

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=23&rect=115,205,856,365|LSM2106 L8 - Cellular Oxygenation, p.23]]


how the Bohr effect regulates physiological oxygen binding to haemoglobin
- products of metabolism
	- metabolism (glucose oxidation) produces CO$_2$ 
	- this CO$_2$ diffuses into red blood cells
	- red blood cells contain the enzyme **carbonic anhydrase** that accelerate the conversion of CO$_2$ to H$_2$CO$_3$
	- CO$_2$ → H$_2$CO$_3$ → H$^+$

- tissue acidity
	- as metabolism occurs in the tissues, the tissues are more acidic
	- this causes the mechanism above to take effect
	- oxygen is released from haemoglobin

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=24&rect=25,7,883,481|LSM2106 L8 - Cellular Oxygenation, p.24]]



### 3.3.2 carbon dioxide

effect of CO$_2$ on oxygen binding
- increasing CO$_2$ causes oxygen dissociation
- it is a negative effector

mechanism
- there are 3 separate mechanisms at play here

1. production of H$^+$ via carbonic anhydrase
	- see [[#3.3.1.1 Bohr effect]]

2. production of H$^+$ via carbamate
	- CO$_2$ reacts with the N-terminus to form a carbamate ion
	- H$^+$ is released in the process
	- followed by the [[#3.3.1.1 Bohr effect]]

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=26&rect=89,249,856,436|LSM2106 L8 - Cellular Oxygenation, p.26]]


3. ionic interaction from carbamate
	- the carbamate ion forms an additional salt bridge that helps stabilise the T state
	- this promotes the release of O$_2$

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=26&rect=90,2,849,253|LSM2106 L8 - Cellular Oxygenation, p.26]]



### 3.3.3 2,3-BPG

2,3-BPG as a negative, allosteric effector of haemoglobin
- how it was discovered
	- highly purified haemoglobin has a **much greater** oxygen affinity than haemoglobin in whole blood
	- therefore, something in whole blood acts as a negative effector

- what is 2,3-BPG?
	- the most abundant organic phosphate in red blood cells
	- synthesised from an intermediate in the glycolytic pathway

- structure of 2,3-BPG
	- highly negatively charged

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=29&rect=276,66,650,264|LSM2106 L8 - Cellular Oxygenation, p.29]]


#### 3.3.3.1 mechanism of 2,3-BPG

mechanism
- central cavity of the T state
	- the T state has a central cavity, that acts as an allosteric site (ie. not near the heme groups)
	- the central cavity is lined with **positively charged amino acids** (for a total of **8 positive charges**)
	- the central cavity is formed by the $\beta$ subunits

- cross-linking mechanism
	- the highly negatively charged 2,3-BPG forms multiple, strong ionic bonds with the central cavity
	- this forms cross links between the two $\beta$ chains

- stabilisation of the T state
	- cross-linking heavily stabilises the T state
	- oxygen is released

- transition to R state
	- when venous blood returns to oxygen-rich lungs, oxygen saturates the heme groups
	- this causes haemoglobin to transition to the R state
	- during this shift, the subunits rotate to cause the **central cavity to shrink**
	- 2,3-BPG is physically squeezed and expelled from the pocket


![[LSM2106 L08 - Cellular Oxygenation.pdf#page=30&rect=161,20,408,327|LSM2106 L8 - Cellular Oxygenation, p.30]]





#### 3.3.3.2 function of 2,3-BPG

function of 2,3-BPG
- similar to how [[#3.3.1 protons]] regulate the release of oxygen in tissues, 
- 2,3-BPG regulates the release of oxygen

- if there was no 2,3-BPG,
	- haemoglobin would behave similarly to myoglobin
		- we would observe the oxygen dissociation curve of haemoglobin to have a **hyperbolic shape** 
	- haemoglobin would bind to O$_2$ so tightly that it would refuse to release a sufficient amount in tissues

- 2,3-BPG as an adaptable tool
	- if you were to travel to high altitudes, 
	- our body can **synthesise more** 2,3-BPG
	- this forces haemoglobin to release more O$_2$ at tissues

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=32&rect=107,32,838,410|LSM2106 L8 - Cellular Oxygenation, p.32]]


- how increasing 2,3-BPG helps in high altitudes
	- at sea level
		- saturation at lungs: 100%
		- saturation at tissues: 75%
		- net delivery = 100 - 75 = 25%

	- at high altitude
		- saturation at lungs: 90%
		- saturation at tissues: 75%
		- net delivery = 90 - 75 = 15% (suffocating)

	- with 2,3-BPG increase
		- affinity of haemoglobin to oxygen is worse both at lungs and at tissues
		- however, the effect is greater in tissues than it is in lungs (see oxygen dissociation curve)

		- saturation at lungs: 88%
		- saturation at tissues: 50%
		- net delivery = 88 - 50 = 38%

	- oxygen dissociation curve
		- with higher 2,3-BPG, shifts right

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=33&rect=13,26,882,535|LSM2106 L8 - Cellular Oxygenation, p.33]]



#### 3.3.3.3 fetal haemoglobin

structural difference of adult vs fetal haemoglobin
- $\gamma$ chain vs $\beta$ chain
	- in $\gamma$ chain, **His 143** is replaced by **serine**

| haemoglobin | structure                               |
| ----------- | --------------------------------------- |
| adult       | 2x $\alpha$ chains + 2x $\beta$ chains  |
| fetal       | 2x $\alpha$ chains + 2x $\gamma$ chains |

- different in positive charges
	- His 143 is present in the **central cavity**, see [[#3.3.3.1 mechanism of 2,3-BPG]]
	- when replaced by a serine, 
	- the total number of positive charges in the cavity drop from 8 to 6

lower affinity of 2,3-BPG
- due to the lesser number of positive charges in the central cavity, 
- 2,3-BPG has a weaker affinity for fetal haemoglobin

effect on oxygen dissociation curve
- curve shifts left

fetal haemoglobin vs adult haemoglobin

| haemoglobin | affinity for oxygen |
| ----------- | ------------------- |
| fetal       | greater             |
| adult       | lower               |

biological function of fetal haemoglobin
- allows transfer of O$_2$ from **maternal oxyhaemoglobin** to **fetal deoxyhaemoglobin**
- ie. the fetus has a higher priority for oxygen

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=35&rect=54,28,448,328|LSM2106 L8 - Cellular Oxygenation, p.35]]





## 3.4 entire process of cellular oxygenation

process of oxygen transport
- in lungs
	- deoxyhaemoglobin arrives with no oxygen
	- high pO$_2$ causes haemoglobin to saturate with oxygen 

- in arteries
	- oxyhaemoglobin transports oxygen to tissues

- in capillaries
	- high acidity, caused by:
		- [[#3.3.1 protons]]
		- [[#3.3.2 carbon dioxide]]
	- leads to the release of oxygen

- in veins
	- deoxyhaemoglobin goes to the lungs


process of carbon dioxide release in lungs
- oxygen binds with T state haemoglobin
- this causes protons to be released from His 146 via reverse [[#3.3.1.1 Bohr effect]]
- H$^+$ combines with HCO$_3 ⁻$ to form CO$_2$ and H$_2$O
$$
\ce{H+ + HCO3- <=> HCO2 + H2O}
$$

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=27&rect=9,4,905,461|LSM2106 L8 - Cellular Oxygenation, p.27]]



## 3.5 comparing myoglobin vs haemoglobin

myoglobin vs haemoglobin

|                                 | myoglobin                                                         | haemoglobin                                                                                   |
| ------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| location                        | muscle fibres                                                     | red blood cells                                                                               |
| function                        | provide localised O$_2$ reserves for times of intense respiration | transport O$_2$ from the lungs to the tissues, and transport CO$_2$ from tissues to the lungs |
| mobile?                         | stationary, in muscles                                            | mobile, transported by bloodstream                                                            |
| subunits                        | monomer                                                           | tetramer                                                                                      |
| cooperativity between subunits? | no                                                                | yes, displays cooperativity in O$_2$ binding                                                  |


comparing structure
- haemoglobin $\alpha$ and $\beta$ subunits are structurally similar to myoglobin

- exact amino acid sequences
	- highlighted in grey: conserved amino acids between myoglobin and haemoglobin subunits
	- highlighted in pink: conserved amino acids in all known globins in species
		- this includes His E7 and His F8
	- the top is the N terminus

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=12&rect=32,4,840,536|LSM2106 L8 - Cellular Oxygenation, p.12]]




# 4. oxygen dissociation curves

oxygen dissociation curve

|        | axes                                | units | explanation                                                                                                            |
| ------ | ----------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------- |
| x axis | partial pressure of oxygen (pO$_2$) | mmHg  | how much oxygen is available in fluid  surrounding the protein<br>low: 20 - 40 mmHg<br>high (in lungs): 100 - 120 mmHg |
| y axis | % saturation with O$_2$             | %     | how full the proteins are with O$_2$                                                                                   |

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=14&rect=101,3,863,458|LSM2106 L8 - Cellular Oxygenation, p.14]]



comparing curves for myoglobin and haemoglobin

|             | shape of curve | why?                                                        |
| ----------- | -------------- | ----------------------------------------------------------- |
| myoglobin   | hyperbolic     | monomer with 1 heme group                                   |
| haemoglobin | sigmoidal      | tetramer with 4 heme groups, that display **cooperativity** |

- why myoglobin is hyperbolic
	- with only 1 heme group, oxygen binding is an independent event
	- myoglobin’s affinity for oxygen is constant and very high
	- the curve shoots up steeply at low pO$_2$ 

- why haemoglobin is sigmoidal
	- the 4 subunits physically influence each other
	- haemoglobin’s affinity for oxygen depends on how much oxygen is already bound

| pO$_2$                          | haemoglobin affinity            |
| ------------------------------- | ------------------------------- |
| low                             | low affinity for O$_2$          |
| middle (1 or 2 O$_2$ molecules) | increased affinity for O$_2$    |
| high                            | all 4 subunits become saturated |


# 5. sickle cell anaemia

what is sickle cell anaemia?
- it occurs when red blood cells appear in a crescent shape rather than their normal doughnut shape

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=36&rect=74,15,858,287|LSM2106 L8 - Cellular Oxygenation, p.36]]


## 5.1 genetic cause of sickle cell anaemia


genetic cause
- this is a genetic disorder caused by a **point mutation** in the $\beta$ haemoglobin subunit

- naming of the mutant chain
	- the mutant $\beta$-haemoglobin chain is designated as $\beta ^s$
	- the resulting $\alpha 2 \beta ^s 2$ is referred to as HbS

 - point mutation
	 - in normal HbA
		 - in the $\beta$ chain at position 6, there is a glutamate (Glu) residue
		 - Glu is negatively charged and highly hydrophilic
		 - it sits on the exterior of the protein surface, interacting with blood plasma

	- in mutant HbS
		- glutamate is swapped for valine (Val)
		- valine is non-polar and hydrophobic

## 5.2 effect of mutant valine

effect of valine on HbS
- valine fits perfectly into a specific hydrophobic pocket of the $\beta 1$ subunit
- this can only happen in the **T (deoxy)** form of HbS (as it has both a pocket and a protrusion)
	- T form
	- carbamate form, see [[#3.3.2 carbon dioxide]]
	- 2,3-BPG bound form, see [[#3.3.3 2,3-BPG]]

- structure of T and R states of HbA and HbS

| HbA or HbS? | T or R?   | pocket or protrusion?                       |
| ----------- | --------- | ------------------------------------------- |
| HbA         | R (oxy)   | -                                           |
| HbA         | T (deoxy) | $\beta 1$ pocket                            |
| HbS         | R (oxy)   | $\beta 2$ protrusion                        |
| HbS         | T (deoxy) | **$\beta 1$ pocket + $\beta 2$ protrusion** |

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=38&rect=129,206,755,415|LSM2106 L8 - Cellular Oxygenation, p.38]]


![[LSM2106 L08 - Cellular Oxygenation.pdf#page=37&rect=529,5,873,299|LSM2106 L8 - Cellular Oxygenation, p.37]]


- polymerisation
	- in the R form (oxygenated, in lungs):
		- HbS molecules float around normally, as the valine protrusion has nothing to bind to
	
	- in the T form (deoxygenated, in tissues):
		- the mutant valine on one HbS jams into the pocket of a neighbouring HbS
		- the runaway **hydrophobic interaction** causes individual tetramers to **aggregate and polymerise**
	
	- this forms:
		- long, rigid filaments or fibres

![[LSM2106 L08 - Cellular Oxygenation.pdf#page=39&rect=354,184,856,443|LSM2106 L8 - Cellular Oxygenation, p.39]]


## 5.3 clinical symptoms

clinical effects
- cellular distortion
	- the long, rigid intracellular fibres of polymerised HbS physically push against the inside of the red blood cell membrane
	- this distorts it into the elongated, sharp, sickle shape

1. vascular occlusion
	- normal red blood cells
		- are flexible and squishy
		- can squeeze through tiny capillaries

	- sickle red blood cells
		- are elongated
		- get jammed in capillaries
		- they occlude blood flow to tissues

2. tissue anoxia
	- starvation of downstream tissues of oxygen
	- severe pain


 