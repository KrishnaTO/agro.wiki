Large ontologies such as ENVO can be difficult to understand or navigate upon first glance. As such we have created this guide about how to navigate envo, as well as what types of classes exists within the ontology. 

# Table of contents

## [Viewing ENVO](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#viewing-envo-1)

[View ENVO on the web](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#view-envo-on-the-web)

[View ENVO in protégé](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#view-envo-in-prot%C3%A9g%C3%A9)

## [ENVO Hierarchies](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#envo-hierarchies-1)

[Environmental material](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#environmental-material)

[Astronomical body part](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#astronomical-body-part)

[Biome](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#biome)

[Environmental system process](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#environmental-system-process)

[Physical object quality](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#physical-object-quality)

[Site](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#site)


***


# Viewing ENVO

## View ENVO on the web

The simplest way to browse ENVO is through the [Ontology Lookup Service (OLS) envo browser](https://www.ebi.ac.uk/ols/ontologies/envo). In the OLS web browser you can search for terms by their labels (or identifiers). For example, typing in `rock`, one would see the following:

<img width="650" alt="image" src="https://user-images.githubusercontent.com/12255688/100492959-1959ab00-3100-11eb-87a2-a53454297d16.png">

Clicking on a term such as `rock` you'll get the following:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/12255688/100550869-eff96600-324a-11eb-8594-fd49bcf60e9c.png">

You can use OLS to further explore a terms subclasses in the `Tree view` tab. You can expand or collapse a sub-hierarchy by clicking on the <img width="19" alt="image" src="https://user-images.githubusercontent.com/12255688/100550891-23d48b80-324b-11eb-9ac0-e0cdbc5cbf8b.png"> sign next to a term. From there you can continue to explore the hierarchy by expanding and collapsing sub-hierarchies. 

<img width="150" alt="image" src="https://user-images.githubusercontent.com/12255688/100550906-4f577600-324b-11eb-8a53-3be18ec584f4.png">



## View ENVO in protégé

A more advanced way to browse ENVO, which enables users to view and drill down on the entire file at once is to download [protégé](https://protege.stanford.edu/). 

Once installed click `File`, then `Open from URL...`.

<img width="250" alt="image" src="https://user-images.githubusercontent.com/12255688/100549212-98093200-323f-11eb-9357-c91e7e5551d4.png">

Then in the URI box paste in `http://purl.obolibrary.org/obo/envo.owl`, and click `OK`.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/12255688/100549236-d69eec80-323f-11eb-9e59-d9e94f3869a9.png">

Next click on the `Entities` tab. 

<img width="400" alt="image" src="https://user-images.githubusercontent.com/12255688/100549279-04843100-3240-11eb-8a01-856f9edf9e67.png">

You can click on the small triangles <img width="21" alt="image" src="https://user-images.githubusercontent.com/12255688/100549315-444b1880-3240-11eb-9e96-5687b72b6204.png"> next to terms in order to expand or collapse them to show or hide their subclasses. 

The top level classes can be a little confusing to follow so see the [ENVO Hierarchies](https://github.com/EnvironmentOntology/envo/wiki/Navigating-ENVO#envo-hierarchies-1) section about where to navigate to in order to get started. At any time in protégé you can search for classes by name or ID, by typing `control` and `f` on windows or `command` and `f` on a mac. This will bring up a search box in which you can type into.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/12255688/100549657-372f2900-3242-11eb-9cc2-228298c6916b.png">


***


# ENVO Hierarchies 

At the very top of the ENVO hierarchy you'll find the terms `continuant` and `occurrent`. 

<img width="150" alt="image" src="https://user-images.githubusercontent.com/12255688/100549928-3b5c4600-3244-11eb-9919-299a5209ff04.png">

These terms are from the [Basic Formal Ontology (BFO)](https://basic-formal-ontology.org/), which is the upper level ontology that ENVO uses. There are quite a few details about how BFO represents and divides up various concepts. The very top most level classes are explained as follows: `Continuants` are classes that don't change over time, e.g., a wine glass. `Occurrents` are classes which unfold overtime, e.g., a glass blowing process. 

In order to keep things simple rather than explain more about BFO, the following sections highlight the important hierarchies within ENVO. These are the places to start when searching for ENVO terms. 

### Environmental material

The ENVO `environmental material` hierarchy contains classes representing materials found within environmental systems. Examples of `material entity` classes include: `soil`, `sea water`, and `snow`.  

<img width="350" alt="image" src="https://user-images.githubusercontent.com/12255688/100554961-943cd600-3266-11eb-9e12-8ddc9da38a38.png">


### Astronomical body part

The ENVO `astronomical body part` hierarchy contains classes which represent parts of astronomical bodies which includes planets (such as Earth), stars or moons. Examples of (Earth-centric) `astronomical body part` classes include: `plain`, `lake`, and `volcano`. 

<img width="400" alt="image" src="https://user-images.githubusercontent.com/12255688/100554835-95213800-3265-11eb-8702-8e20a057844d.png">


### Biome

The ENVO `biome` hierarchy classes represent ecosystems to which resident ecological communities have evolved adaptations. Examples of `biome` classes include: `polar biome`, `marine pelagic biome`, and `tropical savanna biome`.  

<img width="450" alt="image" src="https://user-images.githubusercontent.com/12255688/100554899-15e03400-3266-11eb-9dbf-e8d84ff80c82.png">


For more generic `system` classes which do not account for ecological adaptations to a given set of conditions see the ENVO `ecosystem`, and `environmental system` hierarchies. Note that those classes are all under the `system` hierarchy. 

<img width="211" alt="image" src="https://user-images.githubusercontent.com/12255688/100554395-50e06880-3262-11eb-9d51-cf4ab2a0b05d.png">



## Environmental system process

The ENVO `environmental system process` hierarchy contains classes representing processes which occur within environmental systems. Examples of `environmental system process` classes include: `erosion`, `ocean acidification`, and `lightning strike`. 

<img width="400" alt="image" src="https://user-images.githubusercontent.com/12255688/100555042-17f6c280-3267-11eb-9588-050a1bf80d26.png">


## Physical object quality 

The ENVO `physical object quality` hierarchy contains classes which represent characteristics or attributes of physical materials. An example of a quality is the `red` color that we perceive when looking at this Red Delicious apple. 

<img width="100" alt="image" src="https://user-images.githubusercontent.com/12255688/100554703-74a4ae00-3264-11eb-9d8e-6bf95d2fe7e6.png">

Examples of ENVO `physical object quality` classes include: `porosity of soil`, `temperature of air`, and `concentration of phosphate in liquid water`. 

## Site

The ENVO: `site` hierarchy contains classes which refer to spatial areas or regions.  Examples of `site` classes include: `protected area`, `desert oasis` and `archeological site`.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/12255688/100555526-1e3a6e00-326a-11eb-88a6-e6e99ab08f3b.png">
