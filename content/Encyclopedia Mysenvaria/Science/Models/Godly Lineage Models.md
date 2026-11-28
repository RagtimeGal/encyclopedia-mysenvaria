---
title: "Godly Lineage Models"
aliases:
  - "GLMs"
enableToc: true
tags:
  - topic/science/model
type: article
status:
  scope: standard
  progress: wip
  future: []
---

> [!note|callout-wip] [[Meta/Meta|Meta]] || This Article's a Work in Progress!
> This article is currently actively in the process of being written, information it provides may not be canonical, accurate, or otherwise coherent. Think it's in urgent need of completion? File a [GitHub issue](https://github.com/RagtimeGal/encyclopedia-mysenvaria/issues/new/choose).

> [!warning|callout-names] [[Meta/Meta|Meta]] || Placeholders Ahead!
> Some names mentioned in this article are placeholders. Placeholder names may resemble the names of real people, places, or things. They may also be direct descriptions of whatever they are naming. Some may even be random strings of letters or numbers.
>
> Temporary placeholders are used because conlanging is hard. If you've discovered a name which has the perfect opportunity to be updated please file a [GitHub issue](https://github.com/RagtimeGal/encyclopedia-mysenvaria/issues/new/choose).

Godly Lineage Models, or GLMs, are models of the [[Encyclopedia Mysenvaria/Science/Phenomena/Gods|God's]] lineage created and used by [[Encyclopedia Mysenvaria/Science/Branches/Theogenesis|theogenists]] and [[Encyclopedia Mysenvaria/Science/Branches/Astronomy|astronomers]] to classify Gods and help understand various aspects of their relationships and domains. GLMs are similar to traditional [[Encyclopedia Mysenvaria/Science/Models/Lineage|lineage]] models, like those commonly used in [[Encyclopedia Mysenvaria/Science/Branches/Anthropology|anthropology]] and [[Encyclopedia Mysenvaria/Biology/Biology|biology]].

GLMs are modelled based on translations of [[Encyclopedia Mysenvaria/Science/Phenomena/Stars|stars]], in particular those from the [[Encyclopedia Mysenvaria/Geography/Stars/Star Systems/Quickening System|Quickening System]]. GLMs are divided into two categories depending on the translations used: compilation models, and complete models.

Compilation models are created using the translations of multiple authors, coalesced into one unified model. Complete models are created using the complete translations of a single author. Only a handful of astronomers throughout history have translated the entirety of the Quickening System, and for this reason complete models are rare.

One of the most highly regarded GLMs is the Kaleidoscope Model, a complete model originally organized by [[Encyclopedia Mysenvaria/History/Biographies/Temporary Kaleidoscope|Temporary Kaleidoscope]], however only formally published posthumously in *[[Encyclopedia Mysenvaria/Arts/Useful Arts/Literature/Non-fiction/The Collected Works of Kaleidoscope|The Collected Works of Kaleidoscope]]*. 

The basic structure of GLMs does not vary significantly as the mechanisms by which Gods are created does not vary. All Gods—bar [[Encyclopedia Mysenvaria/History/Biographies/Gods/Gods of What Is and Is Not|What Is and Is Not]]—were created during the [[Encyclopedia Mysenvaria/History/God-War Era/Quickening|Quickening]] via [[Encyclopedia Mysenvaria/Science/Phenomena/Gods#Creation & Domains|domain subdivision]] by one or more Gods. What Is and Is Not are the only Gods known to have been created via [[Encyclopedia Mysenvaria/Science/Phenomena/Natural Personification#Material Concentration|material concentration]], and so always serve as the common ancestor of all Gods.
# Models
## Simplified Model
 
```mermaid
flowchart LR

WhatIsNot["What Is & Is Not"]-->CreationQuadrinity
subgraph CreationQuadrinity["Creation Quadrinity"]
    Time["Time"]
    Energy["Energy"]
    Matter["Matter"]
    Space["Space"]
end
Time-->TimeTrinity["Time Trinity"]
Energy-->EnergyGods["Energy Gods"]-->MaterialState
EnergyGods-->EarthGods
EnergyGods-->AtmosphereGods
MaterialState-->EarthGods
MaterialState-->AtmosphereGods
Matter-->ElementalGods
subgraph MaterialGods["Material Gods"]
    ElementalGods["Elemental Gods"]-->IsotopeGods-->MolecularGods
    IsotopeGods["Isotope Gods"]
    MolecularGods["Molecular Gods"]
    ElementalGods-->AllotropeGods["Allotrope Gods"]
end
subgraph PhenomenaGods["Phenomena Gods"]
    Energy-->Structure["Structure"]
    Matter-->Structure-->MaterialState["Material States"]-->StateGods["State Gods"]
    ElementalGods-->StateGods
    EarthGods["Earth Gods"]
    AtmosphereGods["Atmosphere Gods"]
end
```
## Kaleidoscope Model
![[Encyclopedia Mysenvaria/Science/Models/Kaleidoscope Lineage Model.canvas]]
