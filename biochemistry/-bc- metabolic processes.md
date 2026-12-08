---
module:
  - LSM1301
lecture:
  - "4"
resources:
  - "[[LSM1301 L04 - Energy of Life.pdf]]"
links:
date: 2026-09-06
tags:
  - lsm
  - bc
status: false
aliases:
  - metabolism
last reviewed:
---
$\require{mhchem}$
# 1. thermodynamics of metabolic reactions

what is metabolism?
- the sum of chemical reactions in a cell

## 1.1 classification of metabolic reactions

classifications of metabolic reactions
1. exergonic or endergonic
2. catabolism or anabolism

### 1.1.1 exergonic or endergonic

exergonic or endergonic
- in metabolic reactions, energy is stored/supplied in the form of chemical bonds, not thermal energy

|            | energy change         | energy levels of reactant and product | examples             |
| ---------- | --------------------- | ------------------------------------- | -------------------- |
| exergonic  | net release of energy | reactant > product                    | cellular respiration |
| endergonic | net input of energy   | product > reactant                    | photosynthesis       |

### 1.1.2 catabolism or anabolism

catabolism or anabolism

|            | explanation                                           | exergonic or endergonic? |
| ---------- | ----------------------------------------------------- | ------------------------ |
| catabolism | breakdown of complex molecules into simpler molecules | exergonic                |
| anabolism  | synthesis of complex molecules from simpler molecules | endergonic               |




## 1.2 redox reactions in metabolism

summary of redox reactions

|                 | oxidation        | reduction      |
| --------------- | ---------------- | -------------- |
| electrons       | lost             | gained         |
| oxidation state | increases        | decreases      |
| H               | lost             | gained         |
| in respiration  | glucose → CO$_2$ | O$_2$ → H$_2$O |


general rule of how the body generates energy
- the body takes reduced molecules, and oxidises them to release energy
- most metabolic pathways are stairsteps that incrementally oxidised a molecule

- higher energy molecules
	- reduced molecules generally have higher energy
	- oxidising them releases it

- exergonic reactions
	- the whole metabolic pathway is net exergonic




## 1.3 energy carrier molecules

energy carrier molecules are:
- high-energy, unstable molecules
- synthesised at sites of ==exergonic reactions== → energy carrier molecules capture some of the released energy
- consumed at sites of ==endergonic reactions== → energy carrier molecules supply the required energy

energy carrier molecules can transfer energy in two ways
1. chemical bonds
2. electrons → termed “electron carrier molecules”

| method of storing energy | primary role                                      | mechanism                                                   | examples       |
| ------------------------ | ------------------------------------------------- | ----------------------------------------------------------- | -------------- |
| chemical bonds           | direct energy supply for cellular work            | breaking of bonds to release energy                         | ATP            |
| electrons                | shuttles high energy electrons in redox reactions | accepts and donates electrons and protons between molecules | NADH, FADH$_2$ |


examples of energy carrier molecules

| examples of energy carrier molecules | long or short term storage? | where energy is stored |
| ------------------------------------ | --------------------------- | ---------------------- |
| ATP                                  | short term                  | chemical bonds         |
| NADH                                 | short term                  | electrons              |
| FADH$_2$                             | short term                  | electrons              |
| triglycerides                        | long term                   | chemical bonds         |
| starch (in plants)                   | long term                   | chemical bonds         |
| glycogen (in humans)                 | long term                   | chemical bonds         |



### 1.3.1 ATP

ATP is the most common energy carrier molecule
$$
\ce{ATP <=> ADP + Phosphate}
$$

|                                      | exergonic or endergonic | metabolic reactions accompanied:  |
| ------------------------------------ | ----------------------- | --------------------------------- |
| forward reaction (breakdown of ATP)  | exergonic               | endergonic reactions, require ATP |
| backward reaction (formation of ATP) | endergonic              | exergonic reactions, produce ATP  |

structure of ATP
- see [[-bc- nucleic acids#1.1.3 phosphate group]]
- consists of adenine + ribose sugar + phosphates




### 1.3.2 NADH and FADH₂

redox of NADH and FADH$_2$
$$
\ce{NAD+ + H+ + e- <=> NADH}
$$
$$
\ce{FAD + 2H+ + 2e- <=> FADH2}
$$

|                          | NAD$^+$      | NADH          | FAD      | FADH$_2$  |
| ------------------------ | ------------ | ------------- | -------- | --------- |
| oxidised or reduced form | oxidised     | reduced       | oxidised | reduced   |
| ...agent                 | **reducing** | **oxidising** | reducing | oxidising |


what electron carriers do
- **high energy reactants** give electrons to NAD$^+$ to form **energised NADH** → the reactants become low energy products
- NADH passes those electrons on and returns to depleted NAD$^+$, ready to be used again
- the overall process is net **exergonic**, a downhill reaction

- in respiration specifically
	- breakdown of glucose hands electrons to NADH
	- NADH hands electrons to **ETC**
	- in ETC, electrons are handed to oxygen, to form water

|                   | change in e$^-$ | redox    |
| ----------------- | --------------- | -------- |
| glucose → 6CO$_2$ | loses e$^-$     | oxidised |
| 6O$_2$ → 6H$_2$O  | gains e$^-$     | reduced  |




comparison of NADH and FADH$_2$

|                       | NAD$^+$                                                     | FAD                         |
| --------------------- | ----------------------------------------------------------- | --------------------------- |
| full name             | nicotinamide adenine dinucleotide                           | flavin adenine dinucleotide |
| oxidised form         | NAD$^+$                                                     | FAD                         |
| reduced form          | NADH                                                        | FADH$_2$                    |
| what it picks up      | 2e$^-$ + 1H$^+$                                             | 2e$^-$ + **2H$^+$**         |
| made in (per glucose) | glycolysis (2)<br>acetyl-CoA formation (2)<br>TCA (6)<br>10 | TCA (2)<br>2                |
| ATP made per molecule | **3**                                                       | **2**                       |





## 1.3 release of energy

energy can be released in:
1. aerobic pathways
2. anaerobic pathways


|           | require O$_2$? | used by                                        | link                           |
| --------- | -------------- | ---------------------------------------------- | ------------------------------ |
| aerobic   | yes            | most eukaryotes                                | [[#2.1 aerobic respiration]]]  |
| anaerobic | no             | prokaryotes and protists in anaerobic habitats | [[#2.2 anaerobic respiration]] |






# 2. carbohydrate metabolism









# 3. 🟡 lipid metabolism

triglycerides broken down into glycerol and fatty acids

|             | metabolic pathway                 |
| ----------- | --------------------------------- |
| glycerol    | [[#2.1.1 glycolysis]]             |
| fatty acids | beta-oxidation to acetyl-CoA, TCA |


# 4. 🟡 protein metabolism

proteins broken down into amino groups and carbon backbone

|                 | metabolic pathway                             |
| --------------- | --------------------------------------------- |
| carbon backbone | acetyl-CoA, pyruvate, or intermediates of TCA |
| amino groups    | converted to urea and expelled in urine       |
