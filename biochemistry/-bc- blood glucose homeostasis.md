---
module:
  - LSM2106
lecture:
  - "13"
resources:
  - "[[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf]]"
links:
  - "[[-bc- lipids]]"
  - "[[-bc- carbohydrate derivatives]]"
  - "[[-bc- nucleic acids]]"
date: 2026-11-02
tags:
  - lsm
  - bc
status: true
aliases:
last reviewed:
---
$\require{mhchem}$
# 1. blood glucose homeostasis


## 1.1 overview of hormonal control

overview of hormonal control
- blood glucose is regulated by 2 opposing pancreatic hormones
	- **insulin lowers blood glucose**
	- **glucagon raises blood glucose**

- where do the hormones come from
	- intestine and pancreas

	- in the pancreas, islets of langerhans contain:
		- **alpha cells** that make **glucagon**
		- **beta cells** that make **insulin**

- glucose regulation by insulin and glucagon
	- see [[-bc- carbohydrate metabolism#4. regulation of glucose levels]]

| blood glucose level | response                                                                                                                                                                                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| high                | **insulin**: <br>- suppresses **glycogenolysis** (glycogen breakdown)<br>- promotes **synthesis of glycogen**, proteins, and fatty acids<br>- increases glucose uptake into cells<br>- promotes cell growth |
| low                 | **glucagon**:<br>- enhances **glycogenolysis** (glycogen breakdown)<br>- enhances **gluconeogenesis** (de novo glucose production)<br>- suppresses **glycogenesis** and **glycolysis**                      |

- effect of insulin and glucagon on different parts of the body
	- why it promotes reabsorption of glucose in kidney
		1. glucose is a valuable resource
			- the body doesn’t want to lose any glucose
			- the kidney’s glucose transporters are always on, regardless of insulin level
			- when blood glucose is high, glucose levels in kidney filtrate is **also high**
			- insulin acts as a signal for transporters to work harder to reclaim glucose

		2. what happens when blood glucose is low?
			- low glucose concentration makes reabsoption easier
			- the transporters have spare capacity, so all glucose is relcaimed

| tissue         | insulin                                                           | glucagon                            |
| -------------- | ----------------------------------------------------------------- | ----------------------------------- |
| liver          | suppresses glycogenolysis                                         | induces glycogenolysis and releases |
| muscle         | induces glycogen synthesis                                        | -                                   |
| all tissues    | increases uptake of glucose and amino acids                       | -                                   |
| kidney tubules | **increases reabsorption** of glucose from filtrate (to store it) | -                                   |

- comparing insulin vs glucagon

|                               | insulin                        | glucagon                |
| ----------------------------- | ------------------------------ | ----------------------- |
| trigger                       | high blood glucose + incretins | low blood glucose       |
| made by                       | beta cells                     | alpha cells             |
| net effect on blood glucose   | lowers                         | raises                  |
| glycogen                      | build up                       | breakdown               |
| glycolysis vs gluconeogenesis | favours glycolysis             | favours gluconeogenesis |



## 1.2 incretin-triggered insulin secretion

incretin-triggered insulin secretion
- what are incretins
	- gut hormones released when intestinal glucose is high
	- they are **glucagon-like peptide-1** (GLP-1) and **glucose-dependent insulinotropic peptide** (GIP)

- mechanism of incretin triggered insulin secretion
	1. incretin binds to a GPCR receptor in beta cells
		- this activates a G protein

	2. G protein activates **adenylate cyclase** enzyme
		- this enzyme catalyses the cyclisation of ATP to cAMP
		- this raises intracellular cAMP (a second messenger)

	3. cAMP activates **protein kinase A** (PKA) and exchange protein directly activated by cAMP (**EPAC**)

	4. these lead to a closure of the **potassium channel** (KCh)
		- this channel facilitates the movement of K$^+$ out of the cell
		- ATP can cause the signal to close
	
	5. the membrane depolarises (less negative)
		- the change in membrane potential affects the **voltage-gated calcium channels**
		- voltage-gated calcium channels open to facilitate the inflow of Ca$^{2+}$

	6. Ca$^{2+}$ triggers fusion of **insulin-containing cytoplasmic granules** in the membrane
		- they fuse to form a large vesicle
		- the vesicle rises to the membrane and leaves
		- this releases insulin

	7. inactivation of incretins by **dipeptidyl peptidase 4-enzyme** (DDP-4)
		- this enzyme degrades both GLP-1 and GIP, to stop insulin release
		- if not, they will continuously facilitate insulin release



## 1.3 glucose-triggered insulin secretion

glucose-triggered insulin secretion
- mechanism
	1. glucose enters the beta cell through **GLUT2 transporters**
		- this occurs when blood glucose levels are elevated
	
	2. glucose is runs through the entire [[-bc- carbohydrate metabolism]] process
		- ie. pyruvate → acetyl-CoA formation → TCA → ETC → ATP
		- results in elevated ATP levels

	3. ATP inhibits potassium channel
		- same as step 5, continued, in [[#1.2 incretin-triggered insulin secretion]]
	
	4. membrane depolarises
		- triggers voltage-gated calcium channels to facilitate influx of Ca$^{2+}$

	5. Ca$^{2+}$ triggers fusion of **insulin-containing cytoplasmic granules** in the membrane
		- insulin is released


![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=5&rect=180,173,544,454|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.5]]





# 2. insulin


## 2.1 synthesis of insulin

the insulin precursor (preproinsulin) starts as one polypeptide, with pieces in this order

| order | piece                          | fate                    |
| ----- | ------------------------------ | ----------------------- |
| 1     | signal peptide (24 residues)   | cut off in the rough ER |
| 2     | **B-chain** (30 amino acids)   | **kept**                |
| 3     | arginine 31, arginine 32       | trimmed off             |
| 4     | C-peptide (connecting peptide) | cut out and released    |
| 5     | lysine 64, arginine 65         | trimmed off             |
| 6     | **A-chain** (21 amino acids)   | **kept**                |


mechanism of insulin synthesis
- this occurs in beta cells in pancreas

| step | location             | what happens                                                                                  | product                                            |
| ---- | -------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 1    | ribosome to rough ER | translation; signal peptide directs the chain into rough ER                                   | preproinsulin                                      |
| 2    | ER lumen             | - signal peptide cleaved<br>- chains fold → **3 disulfide bonds form**                        | proinsulin                                         |
| 3    | trans-golgi network  | packaged into immature granules in vesicles                                                   | proinsulin in vesicles                             |
| 4    | secretory vesicle    | **prohormone convertases** 1 and 2 cut at 2 positions → C-peptide is released                 | A- and B-chain still carrying extra basic residues |
| 5    | secretory vesicle    | **exoprotease carboxypeptidase**  trims off 2 pairs of basic residues (which are at the ends) | **mature insulin**                                 |

- two types of cutting enzymes
	1. prohormone convertases are **endopeptidases**
		- they cut bonds inside the chain

	2. carboxypeptidase E is an **exopeptidase**
		- they trim residues off the end of a chain
		- the basic residues become the ends after C-peptide is cut out



### 2.1.1 structure of insulin

structure of insulin
- A-chain + B-chain + 3 disulfide bonds

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=7&rect=46,201,293,463|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.7]]





## 2.2 insulin monomer vs hexamer

monomer vs hexamer
- insulin is produced and stored in the body as a **hexamer** (**inactive form** with **long term stability**)
- the monomer form is the **active form**, but **less stable**
- the cell releases monomers from the hexamer form when it needs more insulin

- when does the hexamer form
	- when insulin are in vesicles, but not yet pushed out of the cell
	- they will naturally form the hexameric form

- structure of the hexamer
	- 2 insulin molecules form 1 dimer
	- 3 dimers coordinate around a metal ion (Ca$^{2+}$ or Zn$^{2+}$) to form the hexamer

|           | monomer             | hexamer             |
| --------- | ------------------- | ------------------- |
| made of   | 1 insulin molecule  | 6 insulin molecules |
| function  | active form         | storage             |
| activity  | fast-acting         | inactive            |
| stability | long-term stability | less stable         |


![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=7&rect=46,4,308,190|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.7]]


![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=7&rect=378,162,637,469|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.7]]



## 2.3 insulin receptors

structure of insulin receptor
- this is a receptor tyrosine kinase

- dimer structure
	- the receptor is a dimer 
	- each monomer has an $\alpha$-chain and a $\beta$-chain
	- everything is held together by disulfide bonds

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=8&rect=20,295,330,446|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.8]]



- monomer structure
	- each monomer has 8 distinct domains

| domain                       | number | location                                   | function                                                   |
| ---------------------------- | ------ | ------------------------------------------ | ---------------------------------------------------------- |
| leucine-rich repeat (L1, L2) | 2      | $\alpha$-chain, outside the cell           | part of the insulin binding region                         |
| cysteine-rich (CR)           | 1      | $\alpha$-chain, outside the cell           | sits between L1 and L2                                     |
| fibronectin type III         | 3      | spans both chains, outside the cell        | structural stalk                                           |
| insert domain                | 1      | split between $\alpha$- and $\beta$-chains | structural                                                 |
| transmembrane helices        | 1      | $\beta$-chain, within the membrane         | crosses the membrane                                       |
| **tyrosine kinase**          | 1      | $\beta$-chain, **inside** the cell         | **catalytic** → adds phosphate groups to tyrosine residues |

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=8&rect=346,30,718,455|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.8]]




## 2.4 insulin signalling pathway

receptor binding mechanism
1. insulin binds to the $\alpha$-chains, causing a change in the conformation of the receptor
2. the $\beta$-chains’ tyrosine kinase domains autophosphorylate (ie. phosphorylate its own tyrosine residues using ATP)
3. the tyrosine kinase then phosphorylates a cytoplasmic protein → **insulin receptor substrate 1 (IRS-1)**


effects of insulin receptor binding
- translocation of GLUT4
	- at rest, in muscle and fat cells, GLUT4 is stored in vesicles **inside** the cell
	- insulin triggers the vesicles to fuse with the lipid membrane
	- when insulin falls, GLUT4 is pulled back inside the cell
	- this allows for the selective uptake of glucose depending on blood glucose levels

| s/n | effect                                                           | branch    |
| --- | ---------------------------------------------------------------- | --------- |
| 1   | translocation of GLUT4 to the membrane, **influx of glucose**    | metabolic |
| 2   | glycogen synthesis                                               | metabolic |
| 3   | carbohydrate metabolism → makes ATP                              | metabolic |
| 4   | protein and lipid synthesis (while gluconeogenesis is inhibited) | metabolic |
| 5   | cell growth, proliferation, gene expression                      | growth    |



diagram of all effects of insulin

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=10&rect=52,195,403,465]]


pathways that can be inferred from the diagram
1. inhibition of lipolysis
2. promotion of fatty acid synthesis
3. inhibition of gluconeogenesis
4. promotion of protein synthesis
5. promotion of transcription, DNA synthesis, cell growth


metabolic signalling branch
- this is very different from the standard GPCR mechanism observed in [[#1.2 incretin-triggered insulin secretion]]

- the metabolic signalling branch has two pathways:
	1. the main branch
	2. glycogen synthesis branch

1. the main branch
	1. phosphorylated **IRS-1** activates **phosphatidylinositol 3-kinase (PI3K)**
		- link to [[-bc- lipids#1.3.1.2 signalling activity]]

	2. PI3K converts the membrane lipid PIP2 into PIP3
		- same pathway outlined in [[-bc- lipids#1.3.1.2 signalling activity]]

	3. PIP3 activates 2 kinases:
		- **protein kinase B** (PKB)
		- **protein kinase C** (PKC)

2. glycogen synthesis branch
	- a double negative, see diagram (ie. inhibition of an inhibitor)

	1. **protein kinase B** (PKB) inhibits **glycogen synthase kinase 3** (GSK)

	2. inhibited GSK allows **glycogen synthase** (GS) to run
		- normally, GSK inhibits GS
		- with GSK inhibited, GS is free to run

	3. GS builds glycogen
		- see [[-bc- carbohydrate metabolism#4.1.1 mechanism of glycogenesis]]




# 3. glucagon

structure of glucagon

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=11&rect=85,344,276,443|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.11]]



## 3.1 glucagon receptors

glucagon receptors
- it is a GPCR (7 transmembrane helices), same as [[#1.2 incretin-triggered insulin secretion]]

- glucagon binding to its receptor increases blood glucose by:
	1. increasing glycogenolysis
	2. increasing gluconeogenesis
	3. decreasing glycogenesis
	4. decreasing glycolysis


## 3.2 glucagon signalling pathway

diagram of glucagon signalling pathway
![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=12&rect=64,253,335,465|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.12]]


- explanation of diagram
	- the square means active form
	- the circle means inactive form

- similarity with [[#1.2 incretin-triggered insulin secretion]]
	- both use GPCR, and end up at **protein kinase A** (PKA)
	- however, the function of the PKA in each cell is different:
		- in beta cells in pancreas → PKA closes the potassium channel
		- in liver cells with glucagon receptors → PKA phosphorylates PPK

- end result
	- **glycogen phosphorylase** is activated (breaks down glycogen, see [[-bc- carbohydrate metabolism#4.2.1 mechanism of glycogenolysis]])
	- **glycogen synthase** is deactivated (builds glycogen, see [[-bc- carbohydrate metabolism#4.1.1 mechanism of glycogenesis]])


## 3.3 glucagon control of liver glucose metabolism

diagram of glucose metabolism regulation by glucagon in the liver


![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=13&rect=75,236,324,461|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.13]]

explanation of diagram
- + means activation
- - means deactivation

- net effect of glucagon
	- the diagram shows how:
	- glucagon **inhibits** glycolysis
	- glucagon **activates** gluconeogenesis
	
- example, glucagon effect on FBPase-2
	- glucagon activates enzyme FBPase-2
	- this enzyme converts signalling molecule F(2,6)P2 to an intermediate in glycolysis F6P
	- the signalling molecule F(2,6)P2 is an activator of enzyme FPK1
	- enzyme FPK1 is facilitates the glycolysis pathway, from F6P to F(1,6)P2
	- in essence, glucagon removes the activator molecule for an enzyme responsible for glycolysis progression




# 4. insulin deficiency and resistance


## 4.1 type I diabetes (insulin-dependent)

aetiology
- **autoimmune** destruction of the insulin-producing $\beta$-cells  in pancreas

moa
- no more $\beta$-cells → deficiency of insulin secretion
- insulin also acts on neighbouring $\alpha$-cells to reduce glucagon production
- the net result is **deficient insulin secretion** and **excessive glucagon production**
- this results in elevated blood glucose levels, while the body thinks its in a starving state

- how this also results in diabetic ketoacidosis
	- glucagon stimulates release of fatty acids from triglycerides
	- fatty acids undergo beta-oxidation in the liver → produces lots of acetyl-CoA
	- excess acetyl-CoA is diverted to ketogenesis → produces acidic ketone bodies + acetone
	- blood becomes acidic + acetone gives the fruity breath

	- context on ketogenesis
		- a process where excess acetyl-CoA is converted to ketone bodies, as an alternative fuel source
		- occurs during a starving state, when there is insufficient glucose for TCA


symptoms
1. **glycosuria**
	- refers to blood in urine
	- see [[#1.1 overview of hormonal control]], part on kidney tubular reabsorption of glucose
	- blood glucose levels are so high that the kidney is unable to recover all the glucose

2. polyuria (frequent urination)
	- glucose is an **osmotic diuretic**
	- it pulls water with it

3. symptoms related to decreased cell metabolism
	- increased thirst
	- increased hunger
	- weight loss
	- feeling tired

	- general trend of symptoms
		- the symptoms arise because blood glucose is high, but **glycolysis is inhibited**
		- this means cells can’t make energy → they are in a starving state
		- this explains the symptoms of hunger, fatigue, weigh loss etc

4. poor healing
	- due to effects on blood vessels
	- this is due to 4 factors:
	
	1. **reduced blood flow**
		- glucose makes blood more viscous → it moves poorly through small capillaries
	
	2. mitochondrial superoxide
		- excess glucose overloads mitochondria → this leaks ROS out of the mitochondria
		- damage to vessel lining

	3. O- and N-acetylglucosamine (GlcNac) modification (ie. glycosylation)
		- excess glucose leads to more glycosylation of proteins (see [[-bc- carbohydrate derivatives#1.2.4.5 glycosaminoglycan (GAG)]])
		- this interferes with normal protein function, including endothelial nitric oxide synthase

	4. less endothelial nitric oxide synthase activation
		- less nitric oxide made → which is essential for vasodilation
		- vessels can’t widen

5. **diabetic ketoacidosis**
	- characterised by:
		- metabolic acidosis
		- hyperglycaemia
		- hyperketonaemia (high blood ketone bodies)

	- fruity breath

- does eating more food alleviate symptoms?
	- no
	- the problem is that blood glucose is high, but glycolysis is inhibited
	- even if the patient eats more food, the body can’t convert that glucose into energy
	- it actually exacerbates symptoms, because eating more food increases blood glucose levels even more



## 4.2 type II diabetes (insulin-independent)

aetiology
- both **insulin resistance** and **insulin deficiency** occur
- insulin binds to its receptor normally on fat and muscle cells
- however, there is a defect in signalling to **GLUT4** transporters in the cells
- GLUT4 stays in cells, and glucose uptake is diminished

symptoms
- refer to [[#4.1 type I diabetes (insulin-dependent)]], all symptoms apply

- vascular complications
	1. diabetic retinopathy
		- vessel walls weaken, blood may leak into retina
		- poor blood flow starves retina of oxygen → neovascularisation in retina

	2. peripheral neuropathy
		- poor vascularisation of nerves → nerve damage

	3. poor wound healing


## 4.3 treatments for diabetes


### 4.3.1 incretin-based treatments

incretin-based treatments
1. GLP-1 receptor agonists (incretin mimetics)
	- stimulates insulin production by $\beta$-cells + inhibits glucagon secretion
	- inhibits gastric emptying and reduces appetite

	- incretin mimetics
		- we can make modifications to GLP-1 that makes it **degradation resistant**

2. DDP-4 inhibitors (incretin enhancers)
	- see [[#1.2 incretin-triggered insulin secretion]]
	- DDP-4 is an enzyme that degrades incretins GLP-1 and GIP

	- examples
		- sitagliptin



### 4.3.2 SLGT2 inhibitors

sodium-glucose co-transporter 2 (SGLT2) inhibitors
- function of SGLT2
	- a transporter in the kidney → used to reclaim filtered glucose in urine

- mechanism of glucose reclamation in urine
	- for types of transports, see [[-bc- lipids#4.1 classifications of transport]]

| step | side of cell | transporter         | what moves                                                                                    | type of transport                          |
| ---- | ------------ | ------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------ |
| 1    | blood side   | Na$^+$/K$^+$ ATPase | 3 Na$^+$ out, 2 K$^+$ in                                                                      | primary active<br>electrogenic<br>antiport |
| 2    | urine side   | SLGT2               | Na$^+$ flows in down its gradient, dragging glucose with it (against the gradient of glucose) | secondary active<br>symport                |
| 3    | blood side   | GLUT2               | glucose leaves into blood, down its gradient                                                  | facilitated diffusion<br>uniport           |



![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=17&rect=22,300,426,453|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.17]]

- moa
	- by blocking this transporter, we can force excess glucose out via urine

- examples
	- dapafliglozin



### 4.3.3 glucagon receptor antagonists

glucagon receptor antagonists
1. peptidyl antagonist
	- this is just modified glucagon

	- moa
		- competitive inhibition, see [[-bc- enzymes#3.3.1 competitive inhibition]]
		- competes with glucagon, and blocks the receptor

	- modifications:

| position | native glucagon                                                       | modification                          |
| -------- | --------------------------------------------------------------------- | ------------------------------------- |
| His 1    | free amino group at the front of the chain (the $\alpha$-amino group) | a bulky trinitrophenyl group attached |
| Lys 12   | sidechain amino group                                                 | extended into homoarginine            |


![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=18&rect=37,296,239,451|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.18]]



2. pyrazole-containing derivative
	- a glucagon receptor antagonist

3. skyrin
	- a natural compound that inhibits glucagon-stimulated **cAMP production** and glycogenolysis
	- see [[#3.2 glucagon signalling pathway]]

![[LSM2106 L13 - Integration of Biomolecules in Cellular Function.pdf#page=18&rect=529,154,665,313|LSM2106 L13 - Integration of Biomolecules in Cellular Function, p.18]]

