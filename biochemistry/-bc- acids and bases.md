---
module:
  - LSM2106
lecture:
  - "2"
resources:
  - "[[LSM2106 L02 - pH, Acids, Bases.pdf]]"
links:
  - "[[-bc- chemical interactions in biochemistry]]"
date: 2026-08-17
tags:
  - lsm
  - bc
status: true
aliases:
last reviewed:
---
# 1. pH

physiological pH = 7.4

definition of pH
$$
\ce{pH = -log[H+]}
$$

definition of pOH
$$
\ce{pOH = -log[OH-]}
$$


importance of pH
- many biochemical processes only occur at specific pH

acidic drugs absorbed in acidic environments
- acidic drugs will be uncharge in acidic environments
![[-biochem- acids and bases 17-08-2026-16-31-10.png|500]]
![[-biochem- acids and bases 17-08-2026-16-31-54.png|500]]


# 2. acids and bases


## 2.1 acids

characteristics of acids
- proton donors
- dissociates to produce $H^+$
- low pH

### 2.1.1 strong vs weak acids


|              | strong acid               | weak acid                     |
| ------------ | ------------------------- | ----------------------------- |
| dissociation | fully dissociate in water | partially dissociate in water |

strong acid
$$
\ce{HA + H2O -> A- + H3O+}
$$
- full dissociation

weak acid
$$
\ce{HA + H2O <=> A- + H3O+}
$$
- partial dissociation


### 2.1.2 polyprotic acids

will have multiple dissociable groups

![[-biochem- acids and bases 17-08-2026-16-43-44.png|500]]



## 2.2 bases

characteristics of bases
- proton acceptors
- high pH

## 2.3 acid-base pairs

acids and bases dissociate in pairs
- all acids have a conjugate base
- all bases have a conjugate acid
$$
\ce{HA + H2O <=> A- + H3O+}
$$

|     | acid     | base   |
| --- | -------- | ------ |
| LHS | HA       | $H_2O$ |
| RHS | $H_3O^+$ | $A^-$  |

### 2.3.1 auto-dissociation of water

water acts as its own acid-base pair
$$
\ce{H2O + H2O <=> H3O+ + OH-}
$$

### 2.3.2 dissociation constant, Kₐ

in an equilibrium, 
$$
\ce{HA <=> H+ + A-}
$$
$K_a$ is defined by
$$
\ce{K_a = \frac{[H+][A-]}{[HA]}}
$$

and $pK_a$ is defined by
$$
\ce{pK_a = -log(K_a)}
$$

how to interpret $K_a$ and $pK_a$

|      | $K_a$                          | $pK_a$      |
| ---- | ------------------------------ | ----------- |
| high | strong acid<br>$K_a$ > 1       | weak acid   |
| low  | weak acid<br>$K_a$ < $10^{-3}$ | strong acid |

### 2.3.3 Henderson-Hasselbach equation

$$\text{pH} = \text{p}K_\text{a} + \log\left(\frac{[\text{base}]}{[\text{acid}]}\right)$$
this equation is useful for
- estimating pH of a buffer solution
- determining ratio of \[base]/\[acid] at a particular pH

special case
- when pH = $pK_a$,
$$
\ce{[acid] = [base] }
$$
- when pH > $pK_a$,
	- base will predominate

- when pH < $pK_a$,
	- acid will predominate

![[-biochem- acids and bases 17-08-2026-16-28-06.png|500]]



# 3. buffers

a buffer is
- a solution containing an acid and its conjugate base
- designed to resist pH changes when either acid or bases are added to it

a buffer works by
1. removing $H^+$ ions when they are in excess
	- conjugate base takes up excess protons
$$
\ce{A- + H+ <=> HA}
$$

2. donating $H^+$ ions when they are low
	- acid donates protons
$$
\ce{HA + OH- <=> H2O + A-}
$$
effective buffering range
- occurs in $pH = pKa ± 1$

| at $pH =$ | ratio of \[base] : \[acid] |
| --------- | -------------------------- |
| $pKa + 1$ | 10 : 1                     |
| $pKa$     | 1 : 1                      |
| $pKa - 1$ | 1 : 10                     |



## 3.1 titrations

when we perform a titration, 
- a buffer is formed 

at the midpoint of a titration curve, 
- \[acid] = \[base]
- the buffer is at maximum buffering capacity, hence the slope (change in pH) is shallowest
- pH = $pK_a$

![[-biochem- acids and bases 17-08-2026-16-39-28.png|500]]

### 3.1.1 titration curves of polyprotic acids

![[-biochem- acids and bases 17-08-2026-16-44-49.png|300]]![[-biochem- acids and bases 17-08-2026-16-45-16.png|500]]

## 3.2 biological buffers

biological buffers

| buffer                   | use                                     |
| ------------------------ | --------------------------------------- |
| phosphate                | intracellular buffering agent           |
| bicarbonate system       | buffering agent in blood                |
| amino acids and proteins | provides some buffering, but minor only |

> [!PDF|yellow] [[LSM2106 L02 - pH, Acids, Bases.pdf#page=45&selection=8,0,11,13&color=yellow|LSM2106 L2 - pH, Acids, Bases, p.45]]
> > Cover a wide range of pH and have chemical groups that can form H+ equilibrium.
> 
> 


### 3.2.1 carbon dioxide/bicarbonate buffer system

blood plasma is buffered by carbon dioxide/bicarbonate buffer system
- breathing is the way we intake carbon dioxide, which helps regulate pH

- heavy breathing/rapid exhalation
	- expels CO$_2$ at a faster rate
	- the equilibrium shifts to compensate, which reduces \[H$^+$]
	- this causes blood to become less acidic (ie. higher pH)

![[-biochem- acids and bases 17-08-2026-16-49-49.png|500]]
![[-biochem- acids and bases 17-08-2026-16-51-22.png|500]]

