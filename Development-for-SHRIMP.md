SHRIMP
======

This page will chronicle our efforts to assist Geoscience Australia in adapting ET_Redux to manage SHRIMP-related workflows and data reduction.

**2016.02.21** : A new release v3.4.3 demonstrates the possibilities for SHRIMP data.  See this [video](https://www.youtube.com/watch?v=hsNmix_qRps).

**2016.02.25** 
## Introduction ##
The initial aim of this project is to parse XML files produced by the SHRIMP control software, and replicate the initial stages of zircon U-Pb geochronology data-processing as implemented in Ken Ludwig's Excel add-in SQUID 2.50.11.02.03 (i.e. 03 February 2011 version). In the short term, we aim to document the elementary algorithms in SQUID 2.50, and demonstrate their successful implementation outside of the restrictive Excel 2003 environment. In the longer term, thoroughly documented SQUID 2.50 algorithms will serve as both a useful starting point for potential redevelopment of SHRIMP data-reduction mathematics, and as a reference point against which such redevelopments can be benchmarked.

A successfully parsed XML file comprises many "runs" (usually called "analyses" in the SHRIMP community; equivalent to "fractions" in IDTIMS). Each analysis comprises measurements at a set of  run-table "entries" (i.e. nuclidic "species" of interest): the set of 10 "species" utilised in the demo XML are [196Zr2O], [204Pb], [204.05background], [206Pb], [207Pb], [208[Pb], [238U], [248ThO], [254UO] and [270UO2]. During an analysis, data acquisition involves several cycles ("scans") through the set of species: each analysis in the demo XML comprises 6-scan data.

Each analysis in the demo XML therefore comprises 60 species/scan combinations (XML: measurement>, herein termed "mass-station"). Each mass-station comprises (i) species-specific data (XML: data name = "species"), collected as a hard-wired value of 10 "integrations", each of which is the integer number of ions counted during sequential time-segments of duration (count_time_sec/10) seconds