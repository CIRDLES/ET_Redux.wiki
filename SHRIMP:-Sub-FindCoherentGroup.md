## SHRIMP: Sub FindCoherentGroup
  
Ludwig's description, with my edits in _italics_:  
  
Using the median, stepwise reject points with greatest weighted residuals until the probability _(Probfit)_ is greater than MinCoherentProb.  
  
* AllN is _the number of_ points passed to this subroutine
* CoherentN is _the number of_ points in the coherent group
* AllX[] and AllSigmaX[] are the values & 1-sigma _ABSOLUTE_ errors of the points passed to this subroutine
* CoherentX[] and CoherentSigmaX[] _are the values & 1-sigma ABSOLUTE errors_ for the coherent group
* Mean, MeanErr (1-sigma), MSWD, ProbFit refer to the coherent group
* _MinCoherentProb is the minimum probability-of-equivalence value (as defined by the user via spinner in Group Me) required for a coherent group_
* MinCoherentFract is the minimum number of points required for a coherent group
* OKval indicates success (or lack of) in finding a coherent group

### Usage
  
FindCoherentGroup(AllN, CoherentN, BadCt, BadOnes[], AllX[], AllSigmaX[], CoherentX[], CoherentSigmaX[], MeanVal, MeanErr, MSWD, Probfit, MinCoherentProb, MinCoherentFract, OkVal  
  
### Mandatory variables  
**AllN**: Integer specifying the number of data-rows.

**AllX**: Vector of double-precision ages/values, from which the coherent group is to be found.   
  
**AllSigmaX**: Vector of double-precision uncertainties (1sigma ABSOLUTE) associated with the ages/values, from which the coherent group is to be found.  
  
**MinCoherentProb**: Double-precision minimum (threshold) value for probability of equivalence needing to be satisfied as part of finding a coherent group. In SQUID 2.50, the target value of MinCoherentProb is user-specified (via spinner) in the "Group Me" screen.

**MinCoherentFract**: Double-precision minimum (threshold) value for the number of data-points in the coherent group (CoherentN) as a fraction of all the points submitted for calculation (AllN) needing to be satisfied as part of finding a coherent group. In SQUID 2.50, the target value of MinCoherentFract (i.e. Coherent N / All N) is user-specified (via spinner) in the "Group Me" screen.  
  
### Optional variables   
**CoherentN**: Integer count of the number of data-rows included in the coherent group, if such a group is found.   
  
**BadCt**: Integer count of the number of analyses rejected from the coherent group, if such a group is found.   
  
**BadOnes**: Vector of integers corresponding to the row-indexes of the analyses rejected from the coherent group, if such a group is found.   

**CoherentX**: Vector of double-precision ages/values within the coherent group, if it is found.   
  
**CoherentSigmaX**: Vector of double-precision uncertainties (1sigma ABSOLUTE) associated with the ages/values within the coherent group, if it is found.  
    
**MeanVal**: Double-precision value of the weighted mean of the coherent group, if it is found.   
  
**MeanErr**: Double-precision 1SIGMA ABSOLUTE uncertainty on the value of the weighted mean of the coherent group, if it is found.    
    
**MSWD**: Double-precision value of the MSWD associated with the weighted mean of the coherent group, if it is found.   
  
**Probfit**: Double-precision value of the probability of equivalence associated with the weighted mean of the coherent group, if it is found.
    
**OkVal**: Boolean specifying whether there exists a coherent group that satisfies BOTH of the user-defined constraints imposed by MinCoherentProb and MinCoherentFract.
  
***  
### Definition of variables  
**Values of type Integer**  
CoherentCt, MaxResIndx, NumCoherent, SpotCt  
   
**Values of type Double**  
MaxRes, MedianVal, MinProb, WtdResid,   
   
**Arrays of type Double**  
SCX, ScXe
  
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
  
Check immediately to see whether the retained values satisfy the coherent group, by calculating a "simple weighted average". Ludwig has defined a separate subroutine for this, called SimpleWtdAv, and which I will document separately to avoid any potential for confusion... but I think it would be much sounder practice if Squid 3 instead invoked the relevant variant of our existing WtdAv-based functions (it might possibly be the 'base-level' Ludwig-library function named "WeightedAverage"? I am not sure).  
  
In broad terms, SimpleWtdAv ignores any potential for an "external error" and its calculation, and there is no provision at all for outlier rejection. It simply takes input vectors of double-precision values (and their 1sigma absolute uncertainties ), and performs the arithmetic necessary to determine a Mean, its 1sigma absolute MeanErr, its MSWD and its Probfit.  
  
    SimpleWtdAv CoherentN, CoherentX[], CoherentSigmaX[], MeanVal, MeanErr, MSWD, Probfit
    --subroutine documented separately, purely for clarity on its exact function
    
    If Probfit > MinCoherentProb
    
      OkVal = TRUE --Job done! No further culling needed
      Exit Sub
      
    End If

But in the vast majority of cases, the remaining set of analyses will be dispersed well beyond the limit imposed by MinCoherentProb, and an iterative process is necessary.
  
    Do --Reduce CoherentN until Probfit exceeds MinCoherentProb

      If ( ( (CoherentN - 1) / AllN ) < MinCoherentFract ) OR (CoherentN < 2)
      --Both conditions relate to CoherentN becoming too small for a coherent group
    
        Exit Sub
      
      End If
      
      MaxRes = 0
      MedianVal = MEDIAN( CoherentX[] )
  
      For CoherentCt = 1 To CoherentN
        WtdResid = ABS( CoherentX[CoherentCt] - MedianVal ) / CoherentSigmaX[CoherentCt]
    
        If WtdResid > MaxRes --i.e. if WtdResid is the largest value thus far
      
          MaxRes = WtdResid
          MaxResIndx = CoherentCt --row-index of data-point that will be rejected
        
        End If --WtdResid > MaxRes
      Next CoherentCt
  
      BadCt = 1 + BadCt --in case Loop departure happens via Exit Sub above, I think

      ReDim SCX[1 To CoherentN], ScXe[1 To CoherentN] --empties SCX and ScXe, and 
      --shortens each vector by 1, for each Loop
  
      For CoherentCt = 1 To CoherentN --write CohX and CohSigmaX to SCX and ScXe

        SCX[CoherentCt] = CoherentX[CoherentCt]
        ScXe[CoherentCt] = CoherentSigmaX[CoherentCt]

      Next CoherentCt
  
      CoherentN = CoherentN - 1 --now decrease CoherentN
      NumCoherent = 0

      ReDim CoherentX[1 To CoherentN], CoherentSigmaX[1 To CoherentN]
      --empties CoherentX and CoherentSigmaX (contents preserved in SCX and ScXe),
      --and shortens each vector by 1, for each Loop
  
      For CoherentCt = 1 To ( CoherentN + 1 ) --because now reading from SCX and ScXe,
      --which at this point are vectors with 1 extra element than CohX and CohSigmaX

        If CoherentCt <> MaxResIndx --i.e. if NOT the biggest outlier in SCX, then write
        --SCX values back to CoherentX, and ScXe values back to CoherentSigmaX:
      
          NumCoherent = 1 + NumCoherent
          CoherentX[NumCoherent] = SCX[CoherentCt] 
          CoherentSigmaX[NumCoherent] = ScXe[CoherentCt]

        End If --CoherentCt <> MaxResIndx

      Next CoherentCt
  
      SimpleWtdAv CoherentN, CoherentX[], CoherentSigmaX[], MeanVal, MeanErr, MSWD, Probfit

    Loop Until Probfit > MinCoherentProb

We only come out the end of this Loop if the MinCoherentProb condition has been satisfied, so now we just need one last check that MinCoherentFract is still satisfied:

    If ( (CoherentN - 1) / AllN ) > MinCoherentFract 

      OkVal = TRUE
      
    End If

    BadCt = 0 --reset from Loop

Finally, reconcile the elements of the final CoherentX[] against the elements of the original AllX[], and use value-differences to identify both the number of 'bad' data-rows (i.e. those eliminated by stepwise rejection as implemented in the Do... Loop), and the index-numbers of those bad rows:  

    For SpotCt = 1 To AllN

      For CoherentCt = 1 To CoherentN

        If CoherentX[CoherentCt] = AllX[SpotCt] 

          Exit For

        End If --CoherentX[CoherentCt] = AllX[SpotCt]

      Next CoherentCt
  
      If CoherentCt > CoherentN --i.e. mismatch because AllX has an element missing from
      --CoherentX because it was designated 'bad' by the Do... Loop

        BadCt = 1 + BadCt
        BadOnes[BadCt] = CoherentCt --i.e. index-number of 'bad' data-row

      End If
  
    Next SpotCt

So far, so good... but this subroutine finishes quite strangely, with an If that appears to completely circumvent the MinCoherentFract constraint!

    If CoherentN > 1 --What is the point of the MinCoherentFract test, if OkVal will be
    --set TRUE for *ANY* CoherentX vector with two or more elements? Don't understand

      OkVal = TRUE
      
    End If --CoherentN > 1

Lastly, tidy up the vector containing the index-numbers of rejected spots (which still has length AllN), preserving its existing contents:  
  
    If BadCt > 0 
      
      ReDim Preserve BadOnes[1 To BadCt]
    
    End If
    
    End Sub