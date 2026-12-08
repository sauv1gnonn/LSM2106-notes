---
module:
  - LSM2106
lecture:
  - "5"
  - "6"
  - "7"
resources:
  - "[[LSM2106 L05 - Forms and Functions of Enzymes.pdf]]"
links:
  - "[[-bc- proteins]]"
date: 2026-09-06
tags:
  - lsm
  - bc
status: true
aliases:
last reviewed:
---
$\require{mhchem}$

# 1. forms and functions of enzymes

this section covers the the physiological characteristics, forms, and functions of enzymes


## 1.1 classification of enzymes

we can classify enzymes based on what types of reactions they catalyse

| class | classification  | type of reaction catalysed                 |
| ----- | --------------- | ------------------------------------------ |
| 1     | oxidoreductases | oxidation-reduction reactions              |
| 2     | transferases    | transfer of functional groups              |
| 3     | hydrolases      | hydrolysis reactions                       |
| 4     | lyases          | group elimination to form C=C              |
| 5     | isomerases      | isomerisation reactions                    |
| 6     | ligases         | bond formation coupled with ATP hydrolysis |


## 1.2 characteristics of enzymes

what is an enzyme?
- a protein catalyst
- increases the velocity of a chemical reaction (rate of reaction)
- and, is not consumed during the reaction it catalyses

- exception, ribozyme
	- ribozymes are **RNA** catalysts
	- they catalyse the cleavage and synthesis of phosphodiester bonds

active site
- the region that binds to a substrate and converts it to a product
- a 3D region usually forming a cleft
- binding of substrate by multiple **weak forces**

the following are characteristics of enzymes
1. higher rates of reaction
	- enzymes accelerate reactions to up to $10^{23}$ times greater than the uncatalysed reaction

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=8&rect=49,218,900,382|LSM2106 L5 - Forms and Functions of Enzymes, p.8]]


2. milder reaction conditions
	- the following is a comparison of the reaction conditions required by enzymes vs chemical catalysts
	- subjecting enzymes to extreme conditions will cause it to denature

|             | enzymes              | chemical catalyst |
| ----------- | -------------------- | ----------------- |
| temperature | below 40$^oC$        | high temperatures |
| pressure    | atmospheric pressure | high pressure     |
| pH          | neutral pH           | extreme pH        |

3. capacity for regulation
	- see [[#4. enzyme regulation]]

4. greater reaction specificity
	- the highly complex protein structure fits a particular substrate uniquely
	- this gives the enzyme stereocontrol over the product formed
	- yield is often >95%

	- this is particularly important in physiological metabolic pathways
		- metabolic processes often involve a cascade of 10+ steps (eg. glycolysis)
		- the lower yield will compound very quickly
		- eg. $95\%^{10}$  vs $50\%^{10}$




## 1.3 cofactors

cofactors are non-protein components required for enzyme activity
$$
\ce{apoenzyme + cofactor <=> holoenzymes}
$$
- apoenzymes are the inactive state
- holoenzymes are the active state


examples of cofactors
1. inorganic metal ions
	- we get metal ions through our diet

| metal ion            | enzymes requiring that metal ion           |
| -------------------- | ------------------------------------------ |
| Mg$^{2+}$            | hexokinase                                 |
| Zn$^{2+}$            | carbonic anydrase<br>alcohol dehydrogenase |
| Fe$^{2+}$, Fe$^{3+}$ | catalase, peroxidase, cytochrome oxidase   |


2. coenzymes (organic molecules), often derivatives of vitamins
	- many vitamins are coenzyme precursors


example, alcohol dehydrogenase (ADH)

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=14&rect=103,342,836,479|LSM2106 L5 - Forms and Functions of Enzymes, p.14]]

 
| molecule in reaction | role in reaction |
| -------------------- | ---------------- |
| ADH                  | enzyme           |
| ethanol              | substrate        |
| acetaldehyde         | product          |
| NAD$^+$              | coenzyme         |
- redox reaction
	- the enzyme ADH catalyses a redox reaction
		- ethanol is oxidised to acetaldehyde
		- NAD$^+$ is reduced to NADH
	- as such, ADH is a class 1 oxidoreductase, see [[#1.1 classification of enzymes]]

- coenzyme
	- NAD$^+$ is used up in the reaction
	- but, it will be regenerated in other independent reactions


![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=15&rect=15,36,936,526|LSM2106 L5 - Forms and Functions of Enzymes, p.15]]



## 1.4 thermodynamics of enzyme catalysis

this section covers how enzymes influence the thermodynamics of physiological reactions

### 1.4.1 Gibbs free energy, ΔG

key terms

| term              | explanation                                                                 |
| ----------------- | --------------------------------------------------------------------------- |
| Gibbs free energy | spontaneity of reaction                                                     |
| transition state  | point of highest free energy;<br>highly unstable and cannot be isolated     |
| activation energy | difference between G$_{\text{reactants}}$ and G$_{\text{transition state}}$ |

spontaneity of reaction

| $\Delta$G | feasibility of reaction            | reactants or products favoured?             |
| --------- | ---------------------------------- | ------------------------------------------- |
| < 0       | spontaneous                        | products                                    |
| = 0       | at equilibrium                     | products and reactants exist in equilibrium |
| \> 0      | not feasible at current conditions | reactants                                   |


![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=17&rect=73,47,423,426|LSM2106 L5 - Forms and Functions of Enzymes, p.17]]


we can define $\Delta$G in the following ways
1. in terms of an equilibrium constant K, where
$$
\ce{reactants <=> products}
$$
$$
\ce{K_{equilibrium} = \frac{[products]}{[reactants]} or, K_{equilibrium} = \frac{k_1}{k_{-1}}}
$$
$$
\ce{\Delta G = -RT ln(K_{equilibrium})}
$$


2. in terms of entropy and enthalpy change
$$
\ce{\Delta G = \Delta H - T\Delta S}
$$


### 1.4.2 enzymes and activation energy

summary of effect on enzymes on thermodynamics of reaction:
- there is no change to equilibrium of reaction
- the only change is to how fast the equilibrium is reached

|                           | reaction with enzyme |
| ------------------------- | -------------------- |
| $\Delta G$                | no change            |
| K$_{\text{equilibrium}}$  | no change            |
| activation energy         | decreases            |
| rate of forward reaction  | increases            |
| rate of backward reaction | **increases**        |


consider the following:
- the oxidation of glucose into CO$_2$ and H$_2$O is highly spontaneous
- yet, even with an unlimited supply of oxygen, the reaction does not occur in standard conditions

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=19&rect=199,401,704,516|LSM2106 L5 - Forms and Functions of Enzymes, p.19]]


- this is because of the high activation energy of the reaction


enzymes reduce activation energy
- the energy levels of the products and reactants do not change
- only the activation energy is reduced

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=20&rect=110,9,549,361|LSM2106 L5 - Forms and Functions of Enzymes, p.20]]






## 1.5 catalytic mechanisms

this section covers the mechanisms enzymes use to accelerate reactions

| s/n | mechanism | explanation                                                                                    |
| --- | --------- | ---------------------------------------------------------------------------------------------- |
| 1   | acid-base | enzyme undergoes an acid-base reaction with the substrate                                      |
| 2   | covalent  | enzyme forms a covalent bond with the substrate                                                |
| 3   | metal ion | a metal ion is involved in one of the four main mechanisms, see [[#1.5.3 metal ion catalysis]] |

### 1.5.1 acid-base mechanism

mechanism
- enzyme can add/remove protons from a ionisable functional group
- the charge exposed makes the species more reactive

the following are amino acids with ionisable groups:
- they will be found commonly at the active site of the enzyme
- the substrate will react with these amino acids in an acid base reaction

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=25&rect=197,22,648,358|LSM2106 L5 - Forms and Functions of Enzymes, p.25]]



RNase A, cleavage of phosphodiester bond
- His12 acts as a base → its pKa is **below** physiological pH (pH > pKa)
- His119 acts as an acid → its pKa is **above** physiological pH (pH < pKa)
- see [[-bc- amino acids#3.2 acid-base properties]], amino acid residues can have their pKa affected by neighbouring residues

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=27&rect=16,5,921,483|LSM2106 L5 - Forms and Functions of Enzymes, p.27]]



### 1.5.2 covalent mechanism

AKA nucleophilic catalysis

mechanism
- transient formation of a catalyst-substrate covalent bond
	- nucleophilic group is on enzyme
	- electrophilic group is on substrate

|           | nucleophilicity | electrons     |
| --------- | --------------- | ------------- |
| enzyme    | nucleophilic    | electron-rich |
| substrate | electrophilic   | electron-poor |

examples of biologically important nucleophiles and electrophiles

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=30&rect=126,90,852,440|LSM2106 L5 - Forms and Functions of Enzymes, p.30]]


difference with base catalysis
- they are highly similar, but:

|                        | proton abstracted? | covalent bond formed? |
| ---------------------- | ------------------ | --------------------- |
| nucleophilic catalysis | no                 | yes, with substrate   |
| base catalysis         | yes                | no                    |




GAPDH covalent catalysis


![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=31&rect=335,149,951,361|LSM2106 L5 - Forms and Functions of Enzymes, p.31]]


![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=32&rect=157,8,861,516|LSM2106 L5 - Forms and Functions of Enzymes, p.32]]





### 1.5.3 metal ion catalysis

metal ions are involved in catalysis in four major ways
1. mediating redox reactions
2. electrostatically stabilising or shielding negative charges (eg. hexokinase)
3. binding to substrates to orient them properly for reaction (chelation)
4. polarisation of substrates

| mechanism | example            |
| --------- | ------------------ |
| 1         |                    |
| 2         | hexokinase         |
| 3         | carbonic anhydrase |
| 4         | carbonic anhydrase |



hexokinase
- what hexokinase does:
	- hexokinase phosphorylates the –CH$_2$OH group on glucose
	- it requires the presence of ATP and Mg$^{2+}$ ions; Mg$^{2+}$ and ATP are complexed together

- role of each species in the reaction

|            | role                                                          |
| ---------- | ------------------------------------------------------------- |
| hexokinase | a transferase/kinase enzyme                                   |
| glucose    | reactant                                                      |
| ATP        | contributes the phosphate group                               |
| Mg$^{2+}$  | stabilises the negative charges on the phosphate oxygen atoms |

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=35&rect=298,9,958,451|LSM2106 L5 - Forms and Functions of Enzymes, p.35]]



carbonic anhydrase
- what carbonic anhydrase does
	- coverts CO$_2$ into bicarbonate ions (HCO$_3^-$) for regulation of blood pH
	- Zn$^{2+}$ ions are required; found in the active site of carbonic anhydrase

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=37&rect=569,378,938,487|LSM2106 L5 - Forms and Functions of Enzymes, p.37]]

- role of each species

|                    | role                                                                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| carbonic anhydrase | a carbon-oxygen lyase                                                                                                                                             |
| H$^+$              | allows for regulation of acidity in blood pH                                                                                                                      |
| Zn$^{2+}$          | 1. mediates deprotonation/polarisation of H$_2$O<br>2. Zn$^{2+}$ coordinates four molecules in a tetrahedral structure<br>3. OH$^-$ produced is held by Zn$^{2+}$ |

- role of Zn$^{2+}$, in depth:
	1. mediates deprotonation/polarisation of H$_2$O
		- Zn$^{2+}$ binds to the oxygen atom on H$_2$O
		- this polarises the O–H bond
		- a histidine residue on carbonic anhydrase undergoes an acid-base reaction with H$_2$O
		- this extracts a proton from H$_2$O, turning it into OH$^-$

	2. coordination of four molecules in a tetrahedral structure
		- a H$_2$O molecule and 3 histidine residues are locked in a tetrahedral structure

		- locking the Zn$^{2+}$ bound water in place
			- the zinc-bound water is too far away from the histidine residue to extract its proton, in the first step (mediation of deprotonation)
			- as such, a hydrogen bond network is formed by linking two water molecules

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=38&rect=46,11,916,535|LSM2106 L5 - Forms and Functions of Enzymes, p.38]]



full mechanism:

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=39&rect=53,6,916,518|LSM2106 L5 - Forms and Functions of Enzymes, p.39]]



## 1.6 models of active site interaction

the two main models of active site interaction:

| s/n | model              | explanation                                                                                                                                                                                                             | range of specificity |
| --- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| 1   | lock and key model | the enzyme’s active site is an exact fit to its substrate                                                                                                                                                               | lower                |
| 2   | induced fit model  | the binding of the substrate induces a conformational change in the enzyme, resulting in a complementary fit once the substrate is bound<br><br>the binding site has a different 3D shape before the substrate is bound | higher               |

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=42&rect=137,14,837,195|LSM2106 L5 - Forms and Functions of Enzymes, p.42]]



## 1.7 effect of temperature and pH on enzymes

pH and temperature can affect enzymatic activity

### 1.7.1 effect of pH

effect of pH
1. ionisation of amino acid residues
	- these residues may be involved in the catalytic activity, such as sidechains in the active site

2. formation/breakage of bonds
	- changes in pH can generate/break intra- and intermolecular bonds
	- this can change the conformation of the enzyme

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=44&rect=128,231,402,466|LSM2106 L5 - Forms and Functions of Enzymes, p.44]]

### 1.7.2 effect on temperature

effect of temperature
1. increase in rate of reaction
	- rate of reaction generally increases because the proportion of substrates that can achieve the transition state increases

2. denaturation of enzyme
	-  beyond a certain temperature, denaturation occurs

![[LSM2106 L05 - Forms and Functions of Enzymes.pdf#page=44&rect=130,0,394,223|LSM2106 L5 - Forms and Functions of Enzymes, p.44]]






# 2. enzyme kinetics



## 2.1 chemical kinetics

kinetics of general chemical reactions

### 2.1.1 rate determining step

in a multi-step reaction, 

|                                      | definition                                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------------------------- |
| intermediate                         | a stable chemical structure which can be isolated                                                 |
| rate determining step /<br>slow step | the step with the highest activation energy (change in energy from reactants to transition state) |
the overall rate of reaction can only be as fast as the slowest step

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=3&rect=115,9,501,414|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.3]]



### 2.1.2 rate of reaction

for a reaction:
$$
\ce{A -> P}
$$

|                  | definition                                                                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| rate of reaction | change of concentration of reactants/products per unit time                                                                                     |
| rate law         | the mathematical relationship between reaction rate and concentration of ==reactants==, where k is the rate constant (proportionality constant) |

we can define rate of reaction as:
$$
v = \frac{d[P]}{dt} ~~~~~~~~~~~~~~ v = - \frac{d[A]}{dt}
$$
or using the rate law:
$$
v = k[A]
$$

### 2.1.3 order of reaction

| order                 | reactants               | unit of rate constant, k |
| --------------------- | ----------------------- | ------------------------ |
| first order reaction  | unimolecular (A → P)    | $s^{-1}$                 |
| second order reaction | bimolecular (A + A → P) | $M^{-1}s^{-1}$           |

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=5&rect=85,5,863,490|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.5]]




## 2.2 graph for enzyme kinetics

all curves for enzyme kinetics

### 2.2.1 product-time curve

for an enzymatic reaction:
$$
\ce{S -> P}
$$

we first get a graph of $\Delta$\[P] against $\Delta t$ (product-time curve)

setup

| setup                | explanation                                                 |
| -------------------- | ----------------------------------------------------------- |
| enzyme and substrate |                                                             |
| buffer               | provides suitable pH range for optimal enzyme activity      |
| timer                | measure time change                                         |
| spectrophotometer    | a way to measure concentration of product at a certain time |


product-time curve

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=7&rect=126,8,441,220|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.7]]




### 2.2.2 Michaelis-Menten plot

AKA velocity-substrate curve

how to determine velocity-substrate curve
1. set up a series of tubes with varying concentration of \[S]
2. plot a product-time curve for each tubes
3. obtain the initial velocity, $v_o$, for each tube
4. plot a graph of $v_o$ against \[S]

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=8&rect=27,7,823,428|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.8]]


shape of the velocity-substrate curve

|                       | initial rate of reaction, $v_o$     | explanation                        |
| --------------------- | ----------------------------------- | ---------------------------------- |
| initial part of curve | increasing, as more substrate added | not all enzyme active sites filled |
| plateau               | constant, independent of \[S]       | all enzyme active sites filled     |

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=9&rect=112,9,881,448|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.9]]



disadvantages of velocity-substrate curve
1. difficulty to assess $V_{max}$ and $K_m$
2. large \[S] required

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=16&rect=122,22,774,256|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.16]]





### 2.2.3 Lineweaver-Burk plot

we can linearise [[#2.3 Michaelis-Menten equation]] into the following form:
$$
\frac{1}{V_o} = \left( \frac{K_m}{V_{max}} \right) \frac{1}{[S]} + \frac{1}{V_{max}}
$$
$$
Y = mX + c
$$

axes and intercepts
1. x axis
$$
\frac{1}{[S]}
$$
2. y axis
$$
\frac{1}{V_o}
$$
3. y intercept
$$
\frac{1}{V_{max}}
$$
4. x intercept
$$
-\frac{1}{K_m}
$$


## 2.3 Michaelis-Menten equation

Michaelis-Menten equation
$$
V_o = \frac{V_{max}[S]}{K_m + [S]}
$$

| term      | definition              | explanation                                                                       |
| --------- | ----------------------- | --------------------------------------------------------------------------------- |
| $V_o$     | initial velocity        |                                                                                   |
| \[S]      | substrate concentration |                                                                                   |
| $K_m$     | michaelis constant      | the concentration at which reaction velocity is half-maximal                      |
| $V_{max}$ |                         | the theoretical maximum value of reaction velocity, that occurs at very high \[S] |



### 2.3.1 derivation

an enzyme-substrate reaction is represented as:

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=11&rect=249,335,740,468|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.11]]

| step | reaction            | forward rate | backward rate | explanation |
| ---- | ------------------- | ------------ | ------------- | ----------- |
| 1    | $\ce{E + S <=> ES}$ | $k_1$        | $k_{-1}$      | binding     |
| 2    | $\ce{ES <=> E + P}$ | $k_2$        | $k_{-2}$      | catalysis   |

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=11&rect=68,4,865,373|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.11]]


![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=12&rect=47,29,932,536|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.12]]


![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=13&rect=62,5,875,528|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.13]]


![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=14&rect=53,16,871,524|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.14]]




### 2.3.2 Vmax

the theoretical maximum reaction velocity

V$_{max}$ in specific activity
- enzyme preparations are usually reported and sold using specific activity

- what is specific activity?
	- units: µmol min⁻¹ µg⁻¹ 

$$
\ce{specific activity = \frac{enzyme activity (µmol / min)}{mass of total protein (mg or~µg)}}
$$
- intuitive way of thinking about it
	- a bucket of protein is scooped out from a cell
	- some of it is the enzyme; most of it is other random proteins
	- if the bucket is mostly junk, we have lots of mass but very little activity → low specific activity
	- as we purify and throw away the junk proteins, we get lower mass and higher activity → higher specific activity

- why this is used as a measure of purity
	- the problem with purification is that you cant count how much enzyme is present, because its always mixed with a bunch of other proteins
	- what we can measure is:
		- enzymatic activity
		- total protein content

- comparison to normal activity

|                   | measures              | units           | depends on                |
| ----------------- | --------------------- | --------------- | ------------------------- |
| activity          | rate                  | µmol / min      | how much enzyme is added  |
| specific activity | rate per protein mass | µmol / min / mg | purity of protein mixture |
| $k_{cat}$         | rate per molecule     | s⁻¹             | nothing → intrinsic       |





### 2.3.3 Michaelis constant, Km

see [[#2.3.1 derivation]] for definitions of $k_1$, $k_2$

definition of $K_m$
$$
K_m = \frac{k_{-1} + k_2}{k_1}
$$
- the substrate concentration that gives half-maximal binding
- an enzyme with a smaller $K_m$ can achieve maximal velocity at lower \[S]
- $K_m$ is unique for each enzyme-substrate pair

mcq fun facts
- K$_m$ is NOT an equilibrium constant → the system was never in equilibrium in the first place
- 


does $K_m$ indicate binding affinity?
- binding affinity is represented by the dissociation constant $K_d$, where:
	- note: as this is a dissociation constant, it refers to $\ce{ES <=>E + S}$
$$
K_d =\frac{[E][S]}{[ES]} = \frac{k_{-1}}{k_1}
$$
- $K_m$ can be expressed in terms of $K_d$
$$
K_m = \frac{k_{-1} + k_2}{k_1} = \frac{k_{-1}}{k_1} + \frac{k_2}{k_1} = K_d + \frac{k_2}{k_1}
$$
- as such, we can see that:
	- $K_m$ is proportional to $K_d$ (ie. binding affinity), with the following assumption:
		- $k_2 << k_1$ or, that $k_2 / k_1 \approx 0$ 
		- intuitively, this means that the **catalytic step** is much slower than the **binding step**





### 2.3.4 turnover number, kcat

definition of $k_{cat}$
- the number of substrate molecules converted into product per enzyme molecule, per unit time, when the enzyme is fully saturated with substrate
- it measures the maximal catalytic activity of the enzyme
$$
k_{cat} = k_2
$$
units
- $s^{-1}$

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=20&rect=76,11,831,529|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.20]]


how to calculate $k_{cat}$ 
1. obtain $V_{max}$ from [[#2.2.2 velocity-substrate curve]] or [[#2.2.3 Lineweaver-Burk plot]]
2. use this equation
$$
k_{cat} = \frac{V_{max}}{[E_T]}
$$
	- where $[E_T]$ is the total enzyme concentration (bound and unbound) when the enzyme is fully saturated (meaning all enzymes are bound)


calculation of $k_{cat}$ from $V_{max}$ in specific activity, see [[#2.3.2 Vmax]]
$$
\ce{k_{cat} = specific activity \times MW}
$$
- this works because:
$$
\ce{\frac{µmol}{min \cdot µg} \times \frac{µg}{µmol} = min⁻¹ }
$$
- assumptions/things to note
	- MW is the molecular weight of the protein mixture
		- if the protein mixture is not pure, we need an average MW
		- if the protein mixture is pure, we can use the MW of the enzyme




### 2.3.4 catalytic efficiency, kcat / Km

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=21&rect=103,5,828,505|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.21]]


$$
\text{catalytic efficiency} = \frac{k_{cat}}{K_m}
$$
at optimal enzyme conditions,
- ie. optimal pH, optimal temperature
- catalytic efficiency will be maximum

units
- M⁻¹s⁻¹ 

what is catalytic efficiency
- at low \[S], we can manipulate the Michaelis-Menten equation to the following:
$$
\ce{v_o \approx \frac{V_{max}[S]}{K_m} = \frac{k_{cat}}{K_m}[E_T][S]}
$$
- as such, catalytic efficiency is the rate constant of the second order reaction of E + S



#### 2.3.4.1 catalytic perfection

 catalytic perfection
 - what is catalytic perfection?
	 - an enzyme approaches catalytic perfection when essentially every encounter with a substrate results in product formation
	 - this requires two conditions:

| s/n | conditions                                      | explanation                                                              | reaction          |
| --- | ----------------------------------------------- | ------------------------------------------------------------------------ | ----------------- |
| 1   | collisions land productively                    | a large fraction of collisions between E and S result in ES being formed | $\ce{E + S → ES}$ |
| 2   | bound substrate commits to the forward reaction | enzyme converts $ES$ to product very quickly                             | $\ce{ES → E + P}$ |

- $k_{diff}$ 
	- why the units is M⁻¹s⁻¹ 
		- this is a second order rate constant
		- second order rate constants involve the collision of two molecules
		- first order rate constants involve something happening to a singular species itself
	
	- what is $k_{diff}$
		- rate constant for collision of two molecules in solution, by random diffusion
		
		- $k_{diff}$ is the ceiling for $k_1$
			- for two molecules, E and S, to form ES, 
			- they first need to collide with one another

|                 | $k_{diff}$ (M⁻¹s⁻¹) |
| --------------- | ------------------- |
| large molecules | 10⁸                 |
| small molecules | 10⁹                 |


- deriving catalytic perfection from catalytic efficiency
$$
\frac{k_{cat}}{K_m} = k_{diff} \times \underbrace{\frac{k_1}{k_{diff}}}_{\text{collision} \to \text{complex}} \times \underbrace{\frac{k_2}{k_{-1}+k_2}}_{\text{complex} \to \text{product}}
$$

	- $k_1 ~~/~~ k_{diff}$, fraction 1
		- the fraction of collisions between E and S that result in the formation of ES 
	
	- fraction 2
		- given that all ES has left (ie. converted to another form), the probability that it has left via the forward reaction (to form product) is the fraction
	
	- how to interpret this result
		- if we get a catalytic efficiency near $k_{diff}$, we can say the enzyme is catalytically perfect
		- we can also divide catalytic efficiency by $k_{diff}$ to get a value for catalytic perfection





### 2.3.5 application

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=15&rect=101,17,852,474|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.15]]



| when:         | order of reaction |
| ------------- | ----------------- |
| \[S] << $K_m$ | first             |
| \[S] = $K_m$  |                   |
| \[S] >> $K_m$ | zero              |

when:
1. \[S] << $K_m$
$$V_o = \frac{V_{max}}{K_m}[S]$$
	- this is a first order reaction
	- slope is a constant

2. \[S] = $K_m$
$$V_o = \frac{V_{max}}{2}$$

3. \[S] >> $K_m$
$$
V_o = V_{max}
$$
	- this is a zero order reaction
	- rate is independent of \[S]



independence of variables

|                   | depends on                 |
| ----------------- | -------------------------- |
| raw activity      | amount, purity, conditions |
| specific activity | purity, conditions         |
| $V_{max}$         | amount of enzyme           |
| $K_m$             | nothing, intrinsic         |
| $k_{cat}$         | nothing, intrinsic         |
| $k_{cat} / K_m$   | nothing, intrinsic         |



# 3. enzyme inhibition

enzyme inhibitors
- molecules that bind to enzymes to reduce their activity

types of enzyme inhibition
1. irreversible inhibition
2. reversible inhibition
	- competitive
	- uncompetitive
	- noncompetitive (pure and mixed)


effect on $K_m$, $V_{max}$

|                | effect on $V_{max}$ | effect on $K_m$                                    | chemical structure similar to substrate? |
| -------------- | ------------------- | -------------------------------------------------- | ---------------------------------------- |
| irreversible   | decrease            |                                                    |                                          |
| competitive    | remains the same    | increase                                           | yes                                      |
| uncompetitive  | decrease            | decreases                                          | not necessarily                          |
| noncompetitive | decrease            | depends,  see [[#3.3.3 noncompetitive inhibition]] | not necessarily                          |


## 3.1 constants

inhibitory constant, degree of inhibition

### 3.1.1 inhibitory constant, Ki

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=26&rect=376,220,948,521|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.26]]

at equilibrium,
- $K_I$ is the equilibrium constant of the backward reaction of $\ce{E + I <=> EI}$
$$
K_I = \frac{[E][I]}{[EI]} = \frac{k_{-3}}{k_{3}}
$$
- interpreting $K_I$

| $K_I$   | explanation                                           |
| ------- | ----------------------------------------------------- |
| smaller | greater binding affinity between enzyme and inhibitor |
| bigger  | lower binding affinity between enzyme and inhibitor   |


determining $K_I$ experimentally
- we can determine $K_m$ with and without the inhibitor 
- this will give us a value for $\alpha$



### 3.1.2 degree of inhibition, α

in enzyme inhibition, $K_m$ and $V_{max}$ can be affected
- they are affected by a mathematical factor, $\alpha$

definition of $\alpha$
$$
\alpha = 1 + \frac{[I]}{K_I}
$$

see each section for where $\alpha$ will apply to in Michaelis-Menten equation


## 3.2 irreversible inhibition

mechanism
- forms covalent bonds with functional groups
- inhibitor cannot dissociate from enzyme

decrease in $V_{max}$
- inhibitor decreases the amount of active enzymes, as 
$$
V_{max} = k_{cat}[E_T]
$$

$K_m$ remains unchanged



## 3.3 reversible inhibition

competitive, uncompetitive, noncompetitive

### 3.3.1 competitive inhibition

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=26&rect=376,220,948,521|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.26]]

mechanism
- competitive inhibitor competes with substrate for the same site on the free enzyme

- why $K_m$ increases
	- drug competes with enzyme for active sites
	- there are less active sites available

- why $V_{max}$ remains the same
	- enzyme capacity remained the same
	- the inhibitor can be displaced from the enzyme by significantly increasing \[S], such that \[S] >> \[I]

properties of competitive inhibitors
- chemical structural is similar to substrate

new Michaelis-Menten equation
$$
K'_m = \alpha K_m
$$
$$
V_o = \frac{V_{max}[S]}{K'_m + [S]}
$$


new Michaelis-Menten plot

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=27&rect=5,32,949,518|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.27]]



### 3.3.2 uncompetitive inhibition

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=31&rect=10,196,525,528|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.31]]

mechanism
- inhibitor binds to enzyme-substrate complex, ES

- why $V_{max}$ decreases
	- inhibitor does not compete with substrate for enzyme’s active site
	- increasing \[S] will only lead to more ES being formed

- why $K_m$ decreases
	- when ESI forms, \[ES] decreases
	- this drives the equilibrium forward, creating the illusion that the enzyme has a higher affinity for the substrate

- ratio of $K_m$ to $V_{max}$
	- remains the same
	- this is the gradient on a Lineweaver-Burk plot, ie. the gradient remains the same

new Michaelis-Menten equation
$$
V_o = \frac{\frac{V_{max}}{\alpha}[S]}{\frac{K_m}{\alpha}+ [S]}
$$

new Michaelis-Menten plot

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=32&rect=140,10,859,520|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.32]]



### 3.3.3 noncompetitive inhibition

![[LSM2106 L06 - Enzyme Kinetics and Inhibition.pdf#page=35&rect=107,231,515,473|LSM2106 L6 - Enzyme Kinetics and Inhibition, p.35]]


mechanism
- inhibitor binds to allosteric site on the enzyme
- inhibitor can bind to both E and ES

- pure noncompetitive inhibition
	- inhibitor binds to E and ES equally well

- mixed noncompetitive inhibition
	- inhibitor binds to ES stronger than E
	- inhibitor binds to E stronger than ES

effect of pure, mixed inhibition on $V_{max}$ and $K_m$
- note how in all cases, $V_{max}$ always decreases
- however, whether $K_m$ remains the same, increases, or decreases determines the type of noncompetitive inhibition

|                  | $V_{max}$ | $K_m$            | $K_I$ and $K'_I$ | $\alpha$ and $\alpha’$ |
| ---------------- | --------- | ---------------- | ---------------- | ---------------------- |
| pure (EI = ESI)  | decreases | remains the same | =                | =                      |
| mixed (ESI > EI) | decreases | decreases        | \>               | \<                     |
| mixed (EI > ESI) | decreases | increases        | \<               | \>                     |

new Michaelis-Menten equation
$$
V_o = \frac{\frac{V_{max}}{\alpha'}[S]}{K_m\left( \frac{\alpha}{\alpha'} \right) + [S]} 
$$

calculating $K_i$ in mixed, noncompetitive inhibition
- there are two $K_i$: $K_i$ and $K_i’$
$$
\ce{E + I <=> EI ~~~~~ \alpha ~=~ 1 + \frac{[I]}{K_i}}
$$
$$
\ce{ES + I <=> ESI ~~~~~ \alpha ' ~=~ 1 + \frac{[I]}{K_i'}}
$$
- the difference between $\alpha$ and $\alpha$’

|           | describes the binding between          |
| --------- | -------------------------------------- |
| $\alpha$  | inhibitor and free enzyme              |
| $\alpha$’ | inhibitor and enzyme-substrate complex |
- how do we get $K_i$?
	- we first need to obtain $\alpha$’ from:
$$
V_{max}' = \frac{V_{max}}{\alpha '}
$$
	- we can then use the known $\alpha$’ in:
$$
K_m' = K_m\left( \frac{\alpha}{\alpha '} \right)
$$



new Lineweaver-Burk plots
1. pure → x intercept identical
2. mixed (ESI < EI) → shorter x intercept
3. mixed (ESI > EI) → longer x intercept
![[-biochem- enzymes 14-09-2026-01-17-27.png]]


# 4. enzyme regulation

regulation of enzyme activity
1. control of enzyme synthesis amounts
2. control of enzyme activity
	- subcellular localisation
	- proteolytic cleavage
	- allosteric regulation
	- covalent modification 

![[LSM2106 L07 - Enzyme Regulation.pdf#page=2&rect=116,18,797,206|LSM2106 L7 - Enzyme Regulation, p.2]]


## 4.1 control of enzyme synthesis amounts



## 4.2 control of enzyme activity


### 4.2.1 subcellular localisation

mechanism
- the cell can control enzyme activity just by moving the enzyme to a “waiting room”
- this separates the cell from the substrate
- once the cell receives a signal, it transports the enzyme to the active compartment


#### 4.2.1.1 regulation of glucokinase activity


| s/n | ways to regulate GK activity        | speed of effect      |
| --- | ----------------------------------- | -------------------- |
| 1   | enzyme’s own kinetic properties     |                      |
| 2   | subcellular localisation            | fast                 |
| 3   | control of enzyme synthesis amounts | slow (hours to days) |


regulation of glucokinase activity
1. background
	- hexose and glucose
		- glucose is a type of hexose
		- a hexose is a 6-membered sugar
		- in the liver, glucose is predominant
	
	- GLUT transporters
		- glucose transporters are embedded in the cell membrane
		- they transport glucose into the cell
		- ECF → cytosol
	
	- function of hexokinases
		- these are enzymes in the first step of glycolysis
		- they phosphorylate hexose
		- this traps glucose in the cell, as the phosphorylated glucose cannot fit into GLUT transporters
	
	- what are isozymes?
		- isozymes catalyse the same chemical reaction
		- but are encoded by different genes
		
		- isozymes might: 
			- be expressed in different tissues and 
			- exhibit different regulatory properties
	
	- isozymes of hexokinases

|                                | found in                  | substrate specificity |
| ------------------------------ | ------------------------- | --------------------- |
| hexokinase 1, 2, 3             | most tissues EXCEPT liver | broad                 |
| hexokinase 4 (AKA glucokinase) | predominant in liver      | glucose               |

![[LSM2106 L07 - Enzyme Regulation.pdf#page=3&rect=86,207,605,527|LSM2106 L7 - Enzyme Regulation, p.3]]


2. utilisation of glucose

| liver                                 | brain                                                           |
| ------------------------------------- | --------------------------------------------------------------- |
| fasting → produce and release glucose | utilise glucose as a major fuel under fed or fasting conditions |
| fed → take up and store glucose       | do not produce glucose                                          |
| express glucokinase                   | express hexokinase 1                                            |



3. characteristics of hexokinase and glucokinase
	- the intrinsic characteristics of glucokinase (high $K_m$) allow it to be regulated

|           | hexokinase (1, 2, 3)                                                    | glucokinase                                                                                                                                                                 |
| --------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| found in  | most tissues except liver                                               | liver                                                                                                                                                                       |
| $K_m$     | ~0.1mM                                                                  | ~10mM                                                                                                                                                                       |
| $V_{max}$ | achieves $V_{max}$ at low \[glucose]                                    | achieves $V_{max}$ at high \[glucose]                                                                                                                                       |
| function  | allow tissues to use glucose efficiently even when blood glucose is low | prevents liver from competing with other organs during starvation, but still efficiently removes surge of glucose after feeding to prevent high blood sugar (hyperglycemia) |
![[LSM2106 L07 - Enzyme Regulation.pdf#page=5&rect=495,127,843,539|LSM2106 L7 - Enzyme Regulation, p.5]]


4. mechanism of glucokinase regulation via subcellular localisation
	- glucokinase regulatory protein (GKRP)
		- GKRP binds to glucokinase to sequester the enzyme in the nucleus, 
		- which inhibits its activity
	
	- when blood glucose is high
		- glucose binds to free glucokinase in cytosol
		- this causes the equilibrium of glucokinase and GKRP-GK to shift towards glucokinase
		- glucokinase is released into cytosol
	
	- when blood glucose is low
		- ratio of F6P to glucose is high
		- F6P binds to an allosteric site on GKRP
		- this induces GKRP to bind to glucokinase to form an inactive GKRP-GK complex
		- the GKRP-GK complex moves to the nucleus

![[LSM2106 L07 - Enzyme Regulation.pdf#page=6&rect=166,207,887,478|LSM2106 L7 - Enzyme Regulation, p.6]]


5. mechanism of glucokinase regulation via transcriptional regulation by insulin
	- blood glucose level rises
	- insulin release increases
	- about half of newly secreted insulin is extracted (bound) by the liver
	- insulin promotes transcription of glucokinase gene
	- there is an increase in glucokinase synthesis



### 4.2.2 proteolytic cleavage

what is proteolytic cleavage?
- a permanent, irreversible form of enzyme regulation, 
- where an inactive precursor protein (called a **zymogen** or proenzyme) is activated when a specific enzyme cuts a piece of it off
- it is like pulling a pin on a grenade

- zymogen activation
	- once the protease activates the enzyme, 
	- it cannot be turned back into the inactive state zymogen

![[-biochem- enzymes 13-09-2026-23-37-14.png]]

mechanism
1. synthesis
	- the cell manufactures the enzyme in the inactive form
	- the zymogen contains extra sequences of amino acids that 
		- block the active site or 
		- prevent the protein from folding into its catalytically active state

2. cleavage
	- a highly specific protease recognises a specific peptide bond and snips it

3. conformational change
	- the removal of that masking peptide causes the remaining protein to spontaneously refold
	- the new shape exposes the active site

4. termination
	- because activation is irreversible, the only way to turn off an enzyme is
		- for the cell to deploy inhibitor proteins
		- or degrade the enzyme entirely


why cells use this strategy
- when the cell needs powerful enzymes ready to go instantly
- but it would be too dangerous to store them in their active forms

1. digestive safety
	- the pancreas produced powerful protein-digesting enzymes
	- if they were synthesised in their active forms, they would readily digest the pancreas itself

	- autocatalysis of trypsin
		- trypsin acts as the master activator of the entire downstream digestive cascade in the small intestine
		- an initial batch of trypsinogen is activated into trypsin by enteropeptidase (an enzyme anchored to the intestinal cell wall)
		- trypsin can recognise the cleavage site on its own zymogen
		- this creates a positive feedback loop
	
	- cross activation of other zymogens
		- trypsin also can act as the trigger for almost all other major pancreatic zymogens secreted in the duodenum
		- it can cleave
			- chymotrypsinogen
			- proelastase
			- procarboxypeptidase

	- pancreatic and gastric zymogens

| origin   | zymogen             | active protease  |
| -------- | ------------------- | ---------------- |
| stomach  | pepsinogen          | pepsin           |
| pancreas | proelastase         | elastase         |
| pancreas | procarboxypeptidase | carboxypeptidase |
| pancreas | trypsinogen         | trypsin          |
| pancreas | chymotrypsinogen    | chymotrypsin     |
![[LSM2106 L07 - Enzyme Regulation.pdf#page=11&rect=128,79,880,459|LSM2106 L7 - Enzyme Regulation, p.11]]



2. rapid cascades
	- blood clotting cascade and apoptosis pathways rely on proteolytic cleavage
	- the cell keeps a massive stockpile of inactive zymogens in blood or the cytoplasm
	- when a signal is received, one enzyme cleaves hundreds of zymogens, which in turn cleave thousands more, creating an instantaneous, explosive biological response

	- blood clotting cascade
		- the body uses a chain reaction where one activated protease cleaves and activates the next zymogen, creating a massive, instantaneous, amplification effect
		
		- the cascade is divided into
			1. intrinsic pathway
				- triggered by internal damage
			
			2. extrinsic pathway
				- triggered by external trauma (like a cut)
			
		- common pathway
			1. factor X to factor Xa
				- both pathways converge at this crucial bottleneck
				
			2. prothrombin to thrombin
				- factor Xa cleaves prothrombin into its active thrombin form
				
			3. fibrinogen to fibrin
				- thrombin cleaves fibrinogen into fibrin
				
			4. polymerisation
				- fibrinogen is a highly soluble, bulky protein 
				- fibrin monomers are highly insoluble, and physically sticky
				- fibrin spontaneously links together into long, tough protein threads to clot the wound

![[LSM2106 L07 - Enzyme Regulation.pdf#page=15&rect=41,6,784,430|LSM2106 L7 - Enzyme Regulation, p.15]]



### 4.2.3 allosteric regulation

what is allosteric regulation?
- regulated by molecules called modulators (or effectors)

- non-covalent binding
	- modulators bind non-covalently at the allosteric site (regulatory subunit)
	- this induces a conformational change in the catalytic subunit

- allosteric enzymes are composed of multiple subunits
	- allosteric enzymes are built from multiple, interconnected protein subunits (multimeric)
	- this is important, as a change on one subunit mechanically forces the adjacent subunits to change shape
	- this creates a highly sensitive, synchronised response across the whole enzyme that reacts to small changes in modulator concentration



types of modulators
- O$_2$ is a homotropic modulator of haemoglobin, see [[-bc- cellular oxygenation#3.2.1 tense and relaxed states]]

| type of modulator       | explanation                               |
| ----------------------- | ----------------------------------------- |
| negative modulators     | allosteric inhibition                     |
| positive modulators     | allosteric activation                     |
| homotropic modulators   | substrate serves as the modulator         |
| heterotropic modulators | modulator is different from the substrate |


- kinetic profile of positive and negative modulators
	- $K_m$ is called $K_{0.5}$ for allosteric enzymes
	- for positive effector, curve shifts up
	- for negative effector, curve shifts down

![[LSM2106 L07 - Enzyme Regulation.pdf#page=18&rect=465,146,765,344|LSM2106 L7 - Enzyme Regulation, p.18]]




cooperative substrate binding property
- binding of a substrate to an active site makes it easier for additional substrates to bind to other sites
- for a multimeric enzyme

![[-biochem- enzymes 14-09-2026-00-46-38.png|100]]
- kinetic profile for cooperative binding
	- cooperative binding will show a sigmoidal kinetic profile, see [[-bc- cellular oxygenation#4. oxygen dissociation curves]]

![[LSM2106 L07 - Enzyme Regulation.pdf#page=18&rect=23,8,544,360|LSM2106 L7 - Enzyme Regulation, p.18]]



allosteric inhibition of threonine dehydratase by L-isoleucine
- in many pathways,
	- the first step is catalysed by an allosteric enzyme
	- the final product acts as a negative modulator for the allosteric enzyme
- this creates a negative feedback loop, where building the end product slows the pathway
- this is an example of heterotropic allosteric feedback inhibition

![[-biochem- enzymes 14-09-2026-01-27-29.png]]


pyrimidine synthesis regulated by feedback inhibition of ATCase
- purine and pyrimidine levels have to be identical 
- ATCase synthesises CTP (a dNTP)

- ATP (purine) acts as a **positive effector**
	- when ATP > CTP, ATP activates ATCase to increase production of CTP

- CTP (pyrimidine) acts as a **negative effector**
	- when CTP piles up, it tells ATCase to stop producing CTP


![[LSM2106 L07 - Enzyme Regulation.pdf#page=20&rect=21,15,886,469|LSM2106 L7 - Enzyme Regulation, p.20]]



### 4.2.4 covalent modification

what is covalent modification
- enzyme consists of regulatory and catalytic domains
- when a chemical group is covalently bonded to a specific regulatory domain of an enzyme:
	- there might be new physical properties (bulk, electric charge)
	- the enzyme undergoes a conformational change
	- this either 
		- opens the active site to promote enzyme activity
		- distorts the active site to inhibit enzyme activity

- phosphorylation
	- most common type of covalent modification
	- Ser / Thr / Tyr becomes phosphorylated via action of a kinase


allosteric regulation of muscle phosphorylase
- see [[-bc- carbohydrate metabolism#4.2.1 mechanism of glycogenolysis]]

- glycogen phosphorylase catalyses the release of glucose units from glycogen
	- it releases 1 glucose unit from glycogen
	- and phosphorylates it to G1P
	
- once G6P and ATP is formed, they acts as a negative modulator of glycogen phosphorylase
	- this stops the release of glucose from glycogen

- ATP vs AMP
	- AMP competes with ATP for the same binding site on glycogen phosphorylase
	- ATP inhibits it;
	- AMP activates it

![[LSM2106 L07 - Enzyme Regulation.pdf#page=22&rect=182,196,818,445|LSM2106 L7 - Enzyme Regulation, p.22]]


- kinetic profile
	- with ATP → $K_m$ increases
	- with AMP → $K_m$ decreases

![[LSM2106 L07 - Enzyme Regulation.pdf#page=23&rect=640,7,881,422|LSM2106 L7 - Enzyme Regulation, p.23]]



- covalent modification of glycogen phosphorylase
	- muscle glycogen phosphorylase exists in two forms
		- active a form
		- less active b form
		
	- during exercise,
		- epinephrine, calcium ions, and AMP are elevated
		- this stimulates phosphorylase kinase to activate glycogen phosphorylase to the a form
		- thus, activating the breakdown of glycogen
		
	- at rest,
		- phosphorylase phosphatase dephosphorylates glycogen phosphorylase 
		- this converts it to the less active b form

![[LSM2106 L07 - Enzyme Regulation.pdf#page=24&rect=96,5,540,437|LSM2106 L7 - Enzyme Regulation, p.24]]




## 4.3 clinical applications

clinical applications
1. diagnostic
2. analytical tools
3. therapeutic tools

### 4.3.1 diagnostic tools

examples
1. creatine kinase as a biomarker for myocardial infarction
2. lactate dehydrogenase
3. aminotransferases in liver disease

measuring plasma enzyme activity
- diagnostic tools take advantage of the fact that:
- in some diseases of tissues and organs, intracellular enzymes are released into plasma due to cell death
- this gives clues about the disease
- enzymes are therefore biomarkers

![[LSM2106 L07 - Enzyme Regulation.pdf#page=26&rect=113,25,819,199|LSM2106 L7 - Enzyme Regulation, p.26]]



creatine kinase (CK) as a biomarker for myocardial infarction
- exist as 3 isozyme

| CK isozyme | subunits | dimer       | found in        |
| ---------- | -------- | ----------- | --------------- |
| CK1        | BB       | homodimer   | skeletal muscle |
| CK2        | BM       | heterodimer | cardiac muscle  |
| CK3        | MM       | homodimer   | other tissues   |

- CK2 is used as a biomarker for myocardial infarction
- electrophoresis can be used to distinguish between CK1, CK2, CK3

![[LSM2106 L07 - Enzyme Regulation.pdf#page=27&rect=113,3,840,242|LSM2106 L7 - Enzyme Regulation, p.27]]


lactate dehydrogenase (LDH) distribution in the body
- LDH has 5 different isozymes
- they are present in different parts of the body
- this makes it a very good biomarker

![[LSM2106 L07 - Enzyme Regulation.pdf#page=29&rect=107,7,849,437|LSM2106 L7 - Enzyme Regulation, p.29]]

![[LSM2106 L07 - Enzyme Regulation.pdf#page=30&rect=66,13,893,529|LSM2106 L7 - Enzyme Regulation, p.30]]


aminotransferases and liver damage
- what are aminotransferases?
	- they are transferase enzymes
	- they move an amino group from an amino acid onto an alpha-keto acid
	- they use pyridoxal phosphate (vitamin B6) as a cofactor

- function of aminotransferases
	- involved in amino acid metabolism
	- they convert alanine and aspartate into TCA intermediate + glutamate

- chemical reactions
$$
\ce{ALT: ~~~ alanine + \alpha -ketoglutarate <=> pyruvate + glutamate}
$$
$$
\ce{AST ~~~ aspartate + \alpha -ketoglutarate <=> oxaloacetate + glutamate}
$$
	- note that pyruvate and oxaloacetate are intermediates in TCA, which is how amino acids get metabolised

- what happens in liver damage?
	- physiological condition
		- aminotransferases are **intracellular** enzymes
		- \[aminotransferases] is thousands of times higher in hepatocytes than in blood plasma
	
	- pathological condition
		- when hepatocytes are damaged by viruses, toxins, drugs, ischaemia etc
		- hepatocytes leak their contents down the concentration gradient (into blood plasma)
	
- what are aminotransferases in serum an indicator of?
	- high amounts of ALT and AST are indicators of liver damage

- difference between ALT and AST

|                      | ALT                         | AST                                          |
| -------------------- | --------------------------- | -------------------------------------------- |
| location in body     | almost exclusively in liver | liver, heart, skeletal muscle, kidney, brain |
| subcellular location | mainly cytosolic            | cytosolic and mitochondrial forms            |
| liver specificity    | **high**                    | low                                          |
| clearance from blood | slower                      | 2x as fast                                   |

- why is ALT more specific than AST as an indicator for liver damage?
	- ALT is found almost exclusively in the liver
	- a raised AST alone could come from a myocardial infarction

- De Ritis ratio (AST / ALT)
	- 



- presence in serum is indicative of liver disease


![[LSM2106 L07 - Enzyme Regulation.pdf#page=31&rect=106,32,850,511|LSM2106 L7 - Enzyme Regulation, p.31]]

### 4.3.2 analytical tools

coupled assays
- a laboratory technique used to measure the activity of an enzyme whose direct chemical reaction produces no observable signal (such as colour change, or light absorbance)
- it works by linking the invisible product of the primary reaction to a second, easily measurable enzymatic reaction

![[LSM2106 L07 - Enzyme Regulation.pdf#page=32&rect=113,17,841,244|LSM2106 L7 - Enzyme Regulation, p.32]]


glucose detection in urine
- H$_2$O$_2$ is an invisible product
- peroxidase converts it to a coloured dye

![[LSM2106 L07 - Enzyme Regulation.pdf#page=33&rect=110,8,826,493|LSM2106 L7 - Enzyme Regulation, p.33]]


enzyme-linked immunoadsorbent assay (ELISA)
- a technique for detecting and quantifying a protein of interest

- purpose of ELISA
	- uses known antibody–antigen specificity to detect and measure how much of a specific molecule is present inside a messy biological sample (like blood serum, urine, or cell lysate)

	- function of the enzyme
		- signal amplification

- ingredients
	- enzyme + antibody conjugate
	- target protein
	- substrate

- principles
	- a layer of target protein is prepared
	- the enzyme-antibody conjugate is added
	- if the enzyme-antibody conjugate binds to the target protein, the whole complex is stuck to the plate
	- the plate is then washed → all unbound enzyme-antibody conjugates get washed off
	- a substrate is added
	- the enzyme digests the substrate to produce a coloured product → this tells us what target proteins effectively bind to the antibody


![[LSM2106 L07 - Enzyme Regulation.pdf#page=34&rect=31,4,870,469|LSM2106 L7 - Enzyme Regulation, p.34]]



1. **Coat** a plastic 96-well plate — the target protein, or a capture antibody, sticks to the well
2. **Block** remaining surface with irrelevant protein so nothing binds non-specifically later
3. **Add sample**, let the target bind
4. **Add enzyme-linked antibody**
5. **Wash** thoroughly — this is what gives specificity, since only bound enzyme remains
6. **Add substrate**, let colour develop
7. **Stop** the reaction and read absorbance


### 4.3.3 therapeutic tools

enzyme inhibitors
- drugs

streptokinase
- a plasminogen activator → used to clear blood clots by simulating a conversion of plasminogen to plasmin
- streptokinase is an enzyme found in streptococcus bacteria

- mechanism
	- streptokinase forms a 1:1 non-covalent complex with plasminogen
	- induces a conformational change in plasminogen that converts it into an enzyme
	- plasminogen activates zymogens


abzymes
- what is an abzyme
	- engineered catalytic antibodies
	- tumours are selectively destroyed while healthy cells are spared from toxic effects

- structure
	- one arm is for tumour cell binding
	- another arm acts as a catalyst for prodrug activation

![[LSM2106 L07 - Enzyme Regulation.pdf#page=36&rect=78,22,884,364|LSM2106 L7 - Enzyme Regulation, p.36]]

- mechanism
	- antibody-catalyst construct is given first
	- it accumulates at the tumour as the antibody arm binds to a tumour surface antigen
	- an inactive prodrug is then given separately; it circulates everywhere in the body
	- the prodrug is only activated at the site of the catalyst arm on the antibody
	- → active cytotoxic drug appears at high concentration in the tumour, and low concentration everywhere else


asparaginase
- context

Asparagine is one of the 20 amino acids. Every cell needs it to build proteins. There are two ways to get it:

1. **Make it yourself** — using an enzyme called asparagine synthetase
2. **Take it from the blood**

Normal lymphocytes can do both. **Leukaemia cells can only do the second** — they've lost the enzyme, so they can't make their own.


- what asparaginase does
	- it destroys asparagine in the blood by converting it to aspartate

- effect
	- a normal cell can convert aspartate to asparagine
	- a tumour cell can’t and undergoes apoptosis

![[LSM2106 L07 - Enzyme Regulation.pdf#page=37&rect=24,20,743,438|LSM2106 L7 - Enzyme Regulation, p.37]]

