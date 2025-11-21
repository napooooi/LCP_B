# LCP-B Project : Analysis of ttW and ttZ decays from the CMS experiment

Bellocci Nicolò
<br>Donà Antonio
<br>Napoleone Giovanni
<br>Poccianti Gabriele

## Introduction

High-energy particle physics aims to understand the fundamental constituents of matter and the interactions that govern them. The Large Hadron Collider (LHC) at CERN provides an unprecedented opportunity to probe these interactions by colliding protons at a center-of-mass energy of 13 TeV. These collisions produce a wide variety of final states, from abundant Standard Model processes such as QCD jet production, to rare events involving heavy particles like the top quark, W/Z bosons, and the Higgs boson.

### Proton–proton collisions and parton dynamics

A proton is not an elementary particle, but a bound state of quarks and gluons (collectively called *partons*). When two protons collide at the LHC, the fundamental interaction occurs between individual partons inside the protons. Each parton carries only a fraction of the proton’s momentum, described by the **parton distribution functions (PDFs)**. The probability of producing a specific final state therefore depends both on the partonic cross section of the hard scattering process and on the PDFs of the incoming partons.

At sufficiently high energies, partons can interact to produce heavy final states, including top quark pairs in association with electroweak bosons. These processes are rare but provide unique information on the electroweak couplings of the top quark.

### Physics motivation for studying ttW and ttZ

The top quark is the heaviest known elementary particle, with a mass close to the electroweak symmetry breaking scale. This makes it particularly sensitive to possible effects of new physics beyond the Standard Model. Measuring the interactions of the top quark with W and Z bosons provides a direct probe of the structure of the electroweak sector.

Two key processes of interest are:
- **ttW production**: a top–antitop pair produced in association with a W boson.
- **ttZ production**: a top–antitop pair produced in association with a Z boson.

Studying these processes is important because:
1. They allow direct measurements of the couplings between the top quark and the W/Z bosons.
2. They test higher-order calculations in perturbative QCD and electroweak theory.
3. They serve as significant backgrounds in searches for new physics, such as supersymmetry or models with additional Higgs bosons.
4. Any deviation from the Standard Model predictions for their cross sections or kinematic distributions could be a sign of new physics.

### Theoretical description of the final states

- In **ttW production**, the event contains two top quarks and an additional W boson. Since each top decays almost exclusively via$t \to W b$, the full final state consists of **three W bosons and two b-jets**. Depending on the W decays (leptonic or hadronic), the observable signatures include:
  - multiple isolated leptons (electrons or muons),
  - jets, including two originating from b quarks,
  - missing transverse energy (MET) from neutrinos.

- In **ttZ production**, the final state contains two top quarks and a Z boson. After top decays, the final state is **two W bosons, one Z boson, and two b-jets**. The Z boson provides a clean experimental signature, especially when it decays into a pair of charged leptons ($e^+ e^-$ or $\mu^+ \mu^-$), producing a characteristic invariant mass peak around the Z mass.

These rich final states make ttW and ttZ accessible in **multilepton channels**, where the background from Standard Model processes is reduced, although not eliminated.


## Project Overview

In this project, two complementary types of datasets are used:

- **Monte Carlo (MC) simulations**: These are generated with event generators (e.g. MadGraph, POWHEG) that simulate the hard scattering process, parton showering, hadronization, and the detector response (via GEANT). MC provides “truth-labeled” samples, where each event is known to originate from a specific process (e.g. ttW, ttZ, or a background such as ttbar, WW, WZ, ZZ, or single top). MC is crucial for modeling both the signal and the expected background contributions.

- **Real collision data**: Collected by the CMS detector at the LHC. In real data, individual events cannot be labeled as signal or background. Instead, data is interpreted statistically, by comparing observed distributions of reconstructed objects (leptons, jets, b-jets, MET) with the predictions from MC. The level of agreement, or possible excess, allows us to extract or constrain the contribution of ttW and ttZ processes.

### Analysis strategy

To identify and measure ttW and ttZ production, the analysis in this first part follows these general steps:

1. **Event reconstruction**: identify leptons, jets, b-jets, and missing transverse energy in each event.
2. **Event selection**: apply kinematic and topological cuts to enrich the sample in signal-like events. Different **signal regions** are defined to target ttW or ttZ. **Control regions** are used to constrain dominant backgrounds (e.g. WZ, ZZ, ttbar).
3. **Comparison with MC**: build histograms of observables (such as leading lepton $p_T$), jet multiplicity, b-tag multiplicity, etc.) and compare stacked background + signal predictions to the real data.
4. **Extract relevant physical features** to understand if thery are useful in performing signal/background discrimination. If so, they will be used in the Neural network feature classification.

### NN for event classification

We now don't have a one-to-one correspondance between a set of the variables and the event class.

We must therefore build a Neural Network for this classification task.

We previously analysed which variables are the most predictive. To do so we computed the AUC of ROC for the MC data for each variable,
obtaining the following ranking:

 
Ranking by Absolute Importance |AUC - 0.5|

 1. ST_total              : AUC = 0.7971
 2. HT_jets               : AUC = 0.7963
 3. nJets                 : AUC = 0.7307
 4. subleadingJet_pt      : AUC = 0.7228
 5. leadingJet_pt         : AUC = 0.7133
 6. nTotLeptons           : AUC = 0.6757
 7. leadingLepton_pt      : AUC = 0.6723
 8. MET_pt                : AUC = 0.6548
 9. subleadingLepton_pt   : AUC = 0.6536
10. nBJets                : AUC = 0.5993
11. sphericity            : AUC = 0.4142
12. centrality            : AUC = 0.5829
13. min_deltaR_lepton_jet : AUC = 0.4242
14. max_deltaR_leptons    : AUC = 0.5755
15. dilepton_mass         : AUC = 0.5423
16. met_lepton_dphi       : AUC = 0.5001


We will now try to use the first $n$ (hyperparameters) variables as input for the classification
-----

