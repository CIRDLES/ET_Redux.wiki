## SHRIMP: Sub FindCoherentGroup
  
Ludwig's description, with my edits in _italics_:  
  
Using the median, stepwise reject points with greatest weighted residuals until the probability _(Probfit)_ is greater than MinCoherentProb. AllN is _the number of_ points passed to sub; CoherentN is _the number of_ points in coherent group;
AllX[] and AllSigmaX[] are the values & 1-sigma _ABSOLUTE_ errors of the passed points; CoherentX[] and CoherentSigmaX[] _are the values & 1-sigma ABSOLUTE errors_ for the coherent group; Mean, MeanErr (1-sigma), MSWD, ProbFit refer to the coherent group; _MinCoherentProb is the minimum probability-of-equivalence value (as defined by the user via spinner in Group Me) required for a coherent group_; MinCoherentFract is the minimum number of points required for a coherent group;
OKval indicates success (or lack of) in finding a coherent group.

### Usage
  
FindCoherentGroup(AllN, CoherentN, BadCt, BadOnes[], AllX[], AllSigmaX[], CoherentX[], CoherentSigmaX[], Mean, MeanErr, MSWD, Probfit, MinCoherentProb, MinCoherentFract, OkVal  
  
### Mandatory variables  
**AllN**: Integer specifying the number of data-rows.

**AllX**: Vector of double-precision ages/values, from which the coherent group is to be found.   
  
**AllSigmaX**: Vector of double-precision uncertainties (1sigma ABSOLUTE) associated with the ages/values, from which the coherent group is to be found.  
  
**MinCoherentProb**: Double-precision minimum (threshold) value for probability of equivalence needing to be satisfied as part of finding a coherent group. In SQUID 2.50, the target value of MinCoherentProb is user-specified (via spinner) in the "Group Me" screen.

**MinCoherentFract**: Double-precision minimum (threshold) value for the number of data-points in the coherent group (CoherentN) as a fraction of all the points submitted for calculation (AllN) needing to be satisfied as part of finding a coherent group. In SQUID 2.50, the target value of MinCoherentFract (i.e. Coherent N / All N) is user-specified (via spinner) in the "Group Me" screen.  
  
### Optional variables   
**CoherentN**: Integer count of the number of data-rows included in the coherent group, if such a group is found.   
  
**BadCt**: Integer count of the number of ANALYSES EXCLUDED FROM? the coherent group, if such a group is found.   
  
**BadOnes**: Vector of integers corresponding to the row-indexes of the ANALYSES EXCLUDED FROM? the coherent group, if such a group is found.   

**CoherentX**: Vector of double-precision ages/values within the coherent group, if it is found.   
  
**CoherentSigmaX**: Vector of double-precision uncertainties (1sigma ABSOLUTE) associated with the ages/values within the coherent group, if it is found.  
    
**Mean**: Double-precision value of the weighted mean of the coherent group, if it is found.   
  
**MeanErr**: Double-precision 1SIGMA ABSOLUTE uncertainty on the value of the weighted mean of the coherent group, if it is found.    
    
**Mean**: Double-precision value of the MSWD associated with the weighted mean of the coherent group, if it is found.   
  
**Probfit**: Double-precision value of the probability of equivalence associated with the weighted mean of the coherent group, if it is found.
    
**OkVal**: Boolean specifying whether there exists a coherent group that satisfies BOTH of the user-defined constraints imposed by MinCoherentProb and MinCoherentFract.
  
***  
### Definition of variables  
**Values of type Boolean**  
NOT YET DONE  
Dim MaxResIndx%, SpotCt%, NumCoherent%, CoherentCt%
Dim MinProb#, WtdResid#, Median#, MaxRes#, SCX#(), ScXe#()
  
***
This subroutine begins by assuming that there is NO coherent group (OkVal = FALSE):
  
    CoherentN = 0
    OkVal = FALSE
    BadCt = 0

    ReDim BadOnes[1 To AllN]

Firstly, eliminate all (non-zero) spot-values for which the 1sigma absolute uncertainty exceeds the value:

    For SpotCt = 1 To AllN
      If AllX[SpotCt] <> 0 
  
        If ABS( AllSigmaX[SpotCt] / AllX[SpotCt] ) < 1 

          CoherentN = 1 + CoherentN

          --Lengthen vectors to accommodate values:
          ReDim Preserve CoherentX[1 To CoherentN]
          ReDim Preserve CoherentSigmaX[1 To CoherentN]

          --Insert values:
          CoherentX[CoherentN] = AllX[SpotCt]
          CoherentSigmaX[CoherentN] = AllSigmaX[SpotCt]

        End If --ABS( AllSigmaX[SpotCt] / AllX[SpotCt] ) < 1
    
      End If --AllX[SpotCt] <> 0
    Next SpotCt

Now check that any such exclusions are not terminal:

    If (CoherentN < 2) OR ( (CoherentN / AllN) < MinCoherentFract )

      Exit Sub
    
    End If
  
Check immediately to see whether the retained values satisfy the coherent group, by calculating a "simple weighted average". Ludwig has defined a separate subroutine for this, called SimpleWtdAv, and which I will document separately to avoid any potential for confusion... but I think it would be much sounder practice if Squid 3 instead invoked the relevant variant of our existing WtdAv-based functions. In broad terms, SimpleWtdAv ignores any potential for an "external error" and its calculation, and there is no provision at all for outlier rejection. It simply takes input vectors of double-precision values (and their 1sigma absolute uncertainties ), and performs the arithmetic necessary to determine a Mean, its 1sigma absolute MeanErr, its MSWD and its Probfit.  
  
    SimpleWtdAv CoherentN, CoherentX[], CoherentSigmaX[], Mean, MeanErr, MSWD, Probfit
