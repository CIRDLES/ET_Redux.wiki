## SQUID 2.50 Sub: EqnInterp 
_[The following is a generalised function, used and reused by SQUID 2.50 on many different occasions during a 'typical' data-reduction. As such, the inputs and outputs of the functions have generalised names. The identities of the specific inputs and outputs are defined when the function is called.]_

The function takes a text-string written as an 'Excel-formatted' equation, including a prescribed format for referencing 'ratios of interest' (square brackets surrounding double-quotes: e.g. ["206/270"] if the specified equation intends to make use of that ratio). It then calculates **EITHER** the error-weighted linear regression of Dodson-interpolated nuclide ratios (or Task equations) vs time, with the regression-error calculated at analysis midtime **OR** the error-weighted mean of Dodson-interpolated nuclide ratios (or Task equations) and its error, independent of time.  The function is intended specifically for use in 'Excel-formatted' equations which **DO** utilise one or more 'ratios of interest': ordinary Excel equations that do not reference any 'ratio of interest' are handled elsewhere.   
  
Note that in **BOTH** cases, the error-weighting relates solely to the y-errors (x-errors associated with timestamps, if applicable, are assumed zero throughout), and that in **BOTH** cases, the calculations use index-adjacent ratio error-correlations as described by Ludwig (2009; http://dx.doi.org/10.1016/j.chemgeo.2009.07.004). Much of the process is similar to that outlined in Step 4 (and many of the same subroutines are reused), but with modifications to reflect the potential for multiple 'ratios of interest' to be used in the text-string equation. The EqnInterp subroutine also uses an 'all-purpose' approximation of the index-adjacent ratio error-correlations, again to deal with the potential for multiple 'ratios of interest'.  
  
Once the value, its error, and its MSWD and probability of fit have been determined, they are tested against a threshold for statistical coherence (probability of fit > 0.1). If this test is failed, each of the constituent data-points are deleted (sequentially, one at a time) and the effect of each rejection on the MSWD derived from the remaining points is assessed. If a deletion decreases the MSWD of the remaining points by a specified factor (which depends on the number of data-points in the input, and the type of calculation specified) **AND** statistical coherence is attained, then the (single) rejection is permitted. If the number of data-points in the input is relatively large (>8 for weighted average, >9 for linear regression), then a search for a second rejection is permitted.  
  
### Usage  
  
EqnInterp(Formula, EqNum, MeanEq, EqValFerr, SqrMinMSWD, WLrej, NoRatSht)  
  
### Mandatory variables  
**Formula**: This is a text-string specifying the equation to be evaluated, in 'Excel format' and with specific syntax wherever a 'ratio of interest' is to be employed (e.g. ["206/238"] when the isotopic ratio 206/238 is included in the equation). In our initial example, this string will be simply:
  
    ={"206/270"]  
  
**EqNum**: Integer defining the index-number of the equation to be evaluated, as an input. In 'U-Pb geochronology' mode, the candidate values span -4 to -1, and then 1 to 50, with the negative indices corresponding to specific 'special equations' (-4 = expression for element concentration [U only, no option for Th in the initial 2016-17 SQUID replication]; -3 = expression for 232Th/238U [if not evaluated directly via dual calibration, and we are not dealing with the dual-calibration case during the initial 2016-17 SQUID replication]; -2 = expression for 208Pb/232Th if evaluated directly via calibration [not applicable in the initial 2016-17 SQUID replication]; -1 = expression for 206Pb/238U [mandatory in the initial 2016-17 SQUID replication]). Positive EqNum values refer to the 'Index' numbers used in the user-defined Task equations. In our initial example, EqNum = -1 because the equation we are evaluating happens to be a 206Pb/238U calibration equation.  
  
**MeanEq**: The calculated 'mean' y-value calculated (EITHER error-weighted linear regression to analysis midtime (**NOT** the y-intercept at x = 0!) OR as error-weighted average independent of time), as an output.  
  
**EqValFerr**: The calculated 1-sigma fractional error of the MeanEq value, as an output.  
  
**SqrMinMSWD**: The calculated Mean Square of Weighted Deviates associated with the Intercept, as an output.  
  
**WLrej**: Integer (= 0 at start of each equation and each analysis) incremented each time a valid rejection is identified.  
  
### Optional variables   
**NoRatSht**: A Boolean dictating whether the EqnInterp output is to be placed on the 'Within-Spot Ratios' sheet (FALSE) or not (TRUE). Its universal default value is FALSE, and FALSE is also the case of interest in the initial 2016-17 SQUID replication.  
  
***  
### Definition of variables  
**Values of type Boolean**  
IsPkOrder, Bad, Singlescan    
  
**Values of type Integer**  
i, NumRatPks, InterpEqCt, NumPksInclDupes, NumRej, sIndx, ScanNum, RatNum, TotalNumRatios, Indx, Num1Denom2, PkOrder, UndupedPk  
  
**Values of type Double**  
InterpTime, InterpTimeSpan, PkFractErr, ScanPkCts, TotRatTime, RedPk1Ht, RedPk2Ht, NetPkCps, EqValTmp, EqFerr, MSWD, PkF1, PkF2, PkTdelt, MidTime, Intercept, SigmaIntercept, CovSlopeInter, MeanTime, MeanEqSig, Slope, SigmaSlope, Probfit, FractInterpTime, FractLessInterpTime  
    
**Vector of length Nspecies (addressed [1 to Nspecies], with Nspecies defined in Step 2) comprising values of type Double**  
PkFSig  
  
**Arrays of size Nscans x Nspecies (addressed [1 to Nscans, 1 to Nspecies], with Nscans defined in Step 2) comprising values of type Double**  
ReducedPkHt, ReducedPkHtFerr    

**Other arrays of size specified below, comprising values of type Double**  
PkInterp, PkInterpFerr, SigRho, EqVal, EqTime, AbsErr, FractErr  
     
***  
### 'Entry test'  
EqnInterp is intended specifically for the evaluation of 'Excel-formatted' equations that *DO** invoke at least one 'ratio of interest' as part of their formulation. In the below code-block, EqnRats is a vector array with length equal to the total number of equations defined for the Task, and for each equation, EqnRats contains an integer value corresponding to the **total** number of 'ratios of interest' invoked in that equation (i.e. all duplicate occurrences of a 'ratio of interest' are counted separately). If the equation is of the 'ordinary Excel' variety (i.e. no 'ratio of interest' invoked), then EqnInterp should not be used. The code also contains a check that Nscans >= 1:    
  
    TotalNumRatios = EqnRats[EqNum]  --in our initial example, TotalNumRatios = 1
      
    If (TotalNumRatios = 0 Or Nscans < 1)  
      MeanEq = _[SQUID error-value]_  
      Exit Sub  
    End If   
  
### EqnInterp
Once a positive value for TotalNumRatios has been established, it is doubled to defined the total number of 'ratio-peaks'. The next step is to define how many double-interpolated values there will be (i.e. 1 when Nscans = 1, and (Nscans - 1) when Nscans > 1):
  
    NumRatPks = 2 * TotalNumRatios    
    Indx = Nscans - 1  
    
    If Nscans = 1
      Singlescan = TRUE  
      sIndx = 1
    Else  
      Singlescan = FALSE  
      sIndx = Indx
    End If
  
_(I know that code-blocks like this are significantly more long-winded than necessary, but I am keen to keep my documentation of the code as explicit and human-readable as possible, particularly with respect to Booleans. Ludwig made extensive use of abbreviated, implicit syntax for Booleans, and the result is that sections of the VBA code are very difficult to understand, particularly in combination with logic tests.)_  
    
With sIndx defined, the sizes of some arrays can now be defined accordingly:
  
    ReDim PkInterpFerr[1 To sIndx, 1 To Nspecies], PkInterp[1 To sIndx, 1 To Nspecies]
  
The next step is to convert SBM peak-heights, calculate uncertainties, and assign 'working' peak-heights ("ReducedPkHt") values to both SBM-normalised data and data not normalised to SBM.  

In the below code-block, EqPkOrd is a three-dimensional array with a 'depth' of 2, with one row for each equation defined for the Task, and one column for each occurrence of a 'ratio of interest' used in that equation (i.e. all duplicate occurrences of a 'ratio of interest' are counted separately). The third dimension of the array corresponds to numerators when 1, and denominators when 2. All values within this array are integers, corresponding to the indices of the numerators and denominators (within the list [1 to Nspecies]: see text at the beginning of Step 3 for a reminder):   
  
    For RatNum = 1 To TotalNumRatios --in our initial example, TotalNumRatios = 1   
      
      For ScanNum = 1 To Nscans
        
        For Num1Denom2 = 1 To 2   
          PkOrder = EqPkOrd[EqNum, RatNum, Num1Denom2]  
          --note that PkOrder = 4 for numerator 206, and 10 for denominator 270  

          If PkOrder > 0
            NetPkCps = PkNetCps[ScanNum, PkOrder] --note that PkNetCps comes from Step 2!
    
            If NetPkCps = _[SQUID error-value]_  
              ReducedPkHt[ScanNum, PkOrder] = _[SQUID error-value]_  
              Exit For
            End If
        
            ScanPkCts = NetPkCps * count_time_sec[PkOrder] --counts for this scan
        
            If ScanPkCts <= 0 And ScanPkCts > 16 --verbatim, seems nonsensical
              ReducedPkHt[ScanNum, PkOrder] = _[SQUID error-value]_
              Exit For
            End If
        
            If SBMCps[ScanNum, PkOrder] <= 0 --note that SBMCps comes from Step 2!
              SbmNorm = FALSE  --looks universal, no recourse to reset to TRUE later?
            End If
        
            If SbmNorm = TRUE --Normalise to SBM counts for the on-peak time
              ScanPkCts = ScanPkCts / SBMCps[ScanNum, PkOrder]
            End If
        
            PkFractErr = PkFerr[ScanNum, PkOrder] --note that PkFerr comes from Step 2!
        
            If SbmNorm = TRUE  
              PkFractErr = sqrt( PkFractErr ^ 2 + 
                             1 / SBMCps[ScanNum, PkOrder] / count_time_sec[PkOrder] )  
            End If
        
            ReducedPkHt[ScanNum, PkOrder] = ScanPkCts / count_time_sec[PkOrder]
            ReducedPkHtFerr[ScanNum, PkOrder] = PkFractErr
          End If
        Next Num1Denom2
        
      Next ScanNum
  
    Next RatNum   
  
The next step is to calculate the time of interpolation (if needed), followed by the interpolated peak-heights:
  
    For ScanNum = 1 To sIndx
  
      If Singlescan = FALSE  
        InterpTimeSpan = 0
    
        For RatNum = 1 To TotalNumRatios --calculate mean time of interpolation  
    
          For Num1Denom2 = 1 To 2
            PkOrder = EqPkOrd[EqNum, RatNum, Num1Denom2]  
    
            If PkOrder > 0  
              InterpTimeSpan = InterpTimeSpan + time_stamp_sec[ScanNum, PkOrder]
                           + time_stamp_sec[1 + ScanNum, PkOrder]  
            End If  
          Next Num1Denom2
      
        Next RatNum
    
        InterpTime = InterpTimeSpan / NumRatPks / 2 --time of interpolation
      End If
      
      For RatNum = 1 To TotalNumRatios --calculate the interpolated peak-heights  
  
        For Num1Denom2 = 1 To 2
          PkOrder = EqPkOrd[EqNum, RatNum, Num1Denom2]
      
          If PkOrder > 0  
      
            If Singlescan = FALSE  
              PkInterp[ScanNum, PkOrder] = _[SQUID error-value]_ --verbatim, but why??
              PkTdelt = time_stamp_sec[1 + ScanNum, PkOrder] -  
                         time_stamp_sec[ScanNum, PkOrder]  
    
              If PkTdelt <= 0  
                GoTo [Bailout 1]  
              End If  
     
              FractInterpTime = (InterpTime - time_stamp_sec[ScanNum, PkOrder]) / PkTdelt
              FractLessInterpTime = 1 - FractInterpTime
              RedPk2Ht = ReducedPkHt[1 + ScanNum, PkOrder]
            End If
        
            RedPk1Ht = ReducedPkHt[ScanNum, PkOrder]  
    
            If RedPk1Ht = _[SQUID error-value]_ Or RedPk2Ht = _[SQUID error-value]_  
              GoTo [Bailout 1]  
            End If  
    
            PkF1 = ReducedPkHtFerr[ScanNum, PkOrder]  
        
            If Singlescan = TRUE  
              PkInterp[ScanNum, PkOrder] = RedPk1Ht
              PkInterpFerr[ScanNum, PkOrder] = PkF1
            Else
              PkInterp[ScanNum, PkOrder] = (FractLessInterpTime * RedPk1Ht) +  
                                           (FractInterpTime * RedPk2Ht)
              PkF2 = ReducedPkHtFerr[1 + ScanNum, PkOrder]
              PkInterpFerr[ScanNum, PkOrder] = sqrt( (FractLessInterpTime * PkF1) ^ 2 +  
                                                     (FractInterpTime * PkF2) ^ 2 )  
            End If
        
          End If
      
        Next Num1Denom2  
    
      Next RatNum  
    
    Bailout 1:
    
    Next ScanNum
  
The next step is to evaluate the equation ('FormulaEval', documented separately), and approximate the uncertainties:  
  
    InterpEqCt = 0

    For ScanNum = 1 To sIndx
      FormulaEval Formula, EqNum, ScanNum, PkInterp, PkInterpFerr, EqValTmp, EqFerr  
      --to be described and documented separately
      
      If (EqFerr > 0 And EqValTmp <> _[SQUID error-value]_)  --very long 'if'
        InterpEqCt = InterpEqCt + 1  
        --define and redefine the following vectors, preserving their contents:
        ReDim Preserve EqVal[1 To InterpEqCt], FractErr[1 To InterpEqCt],  
        AbsErr[1 To InterpEqCt], EqTime[1 To InterpEqCt] 
               
        EqVal[InterpEqCt] = EqValTmp
    
        --Ludwig describes the following as 'a kluge to approximate effect of interpolation  
        --combining peaks'. On 2 April 2010, he commented out the following line:  
        --If piNscans > 2 And Not Singlescan Then EqFerr = EqFerr * 1.2  
    
        AbsErr[InterpEqCt] = Abs(EqFerr * EqValTmp)
        FractErr[InterpEqCt] = EqFerr
    
        If AbsErr[InterpEqCt] = 0  
          AbsErr[InterpEqCt] = 1E-32
          FractErr[InterpEqCt] = 1E-32
        End If
    
        NumPksInclDupes = 0  
        TotRatTime = 0
    
        For UndupedPk = 1 To NoDupePkN[EqNum]
        --NoDupePkN is (I believe) a vector array with length equal to the total  
        --number of equations defined for the Task, and for each equation, NoDupePkN  
        --contains an integer value corresponding to the number of *distinct* species    
        --used in the 'ratios of interest' invoked in the equation.  
      
          PkOrder = EqPkUndupeOrd[EqNum, UndupedPk]  
          --EqPkUndupeOrd is analogous to EqPkOrd, but with duplicates removed.
          IsPkOrder = FALSE  
        
          For RatNum = 1 To TotalNumRatios
        
            For Num1Denom2 = 1 To 2
          
              If EqPkOrd[EqNum, RatNum, Num1Denom2] = PkOrder  
                TotRatTime = TotRatTime + time_stamp_sec[ScanNum, PkOrder]
                NumPksInclDupes = NumPksInclDupes + 1  
               
                If Singlescan = FALSE  
                  TotRatTime = TotRatTime + time_stamp_sec[1 + ScanNum, PkOrder]
                  NumPksInclDupes = NumPksInclDupes + 1
                End If
              
                IsPkOrder = TRUE  
                Exit For --verbatim, but not sure why?
              End If
          
            Next Num1Denom2
        
            If IsPkOrder = TRUE  
              Exit For  
            End If  
         
          Next RatNum
      
        Next UndupedPk  
      
        EqTime[InterpEqCt] = TotRatTime / NumPksInclDupes
      End If
    
    Bailout 3: --doesn't seem to be used, could probably be deleted
    Next ScanNum






  
In Visual Basic, it seems that this final term is defined as a division that yields an integer result, with any remainder discarded (https://msdn.microsoft.com/en-us/library/0e16fywh.aspx), i.e.  
  
    MaxRej = 1 + rounddown( (N - Avg1LinRegr2) / 8 )  
  
Also define the minimum probability of fit (above which there is no need to test the effect of deleting each data-point in sequence), and associated parameters:  
  
    MinProb = 0.1  
    WLrej = 0  
    Pass = 0  
    MinIndex = -1  
  
Fill the y1, y2, SigmaY, SigRho1, SigRho2, and (if required) x1 and x2 matrices from the input Y, SigRho, and X:  
  
    For i = 1 To N  
      y1[i] = Y[i]  
      y2[i] = Y[i]  
      SigmaY[i] = SigRho[i, i]  --diagonal elements of SigRho  
  
      If LinReg = True  
        x1[i] = X[i]  
        x2[i] = X[i]  
      End If  
  
      For j = 1 To N  
        SigRho1[i, j] = SigRho[i, j]  
        SigRho2[i, j] = SigRho[i, j]  
      Next j  
    Next i  
  
This is followed by a curious little manipulation in which all elements of SigmaY less than the median are replaced with the median, for the purpose of defining the diagonal elements of SigRho1 and SigRho2:  
  
    f = max( median(SigmaY), 1E-10 )  
    
    For i = 1 To N  
      SigRho1[i, i] = max( SigRho1[i, i], f)  
      SigRho2(i, i) = SigRho1[i, i]  
    Next i  
  
This is followed by quite a long "do... loop", in which the linear regressions (or weighted means) are calculated firstly with all points included, tested against minimum criteria for statistical coherence (MinProb > 0.1), and if that test is failed, the calculation is repeated with each single data-point rejected sequentially. If the deletion of a single data-point improves the statistical coherence of the calculation *significantly*, one rejection is permitted (and a second is possible if N >= 8 or 9, depending on calculation type):  
  
    Do  
      For i = 0 To N  
        If i = 0  
          Nw = N  --first pass calculation includes all points  
        Else  
          DeletePoint LinReg, N, y1, y2, SigRho1, SigRho2, i, x1, x2  
          --Subroutine 'DeletePoint' documented separately  
          Nw = N - 1  
        End If  
    
        If Nw = 1 And LinReg = False 
          --The VBA code verbatim does not include "LinReg =": I have inferred it,  
          --but it makes sense, and I see no other obvious Boolean candidates.  
          
          ProbW[i] = 1  
          MswdW[i] = 0  
          SigmaInterW[i] = 1  
          InterW[i] = 1  
        ElseIf LinReg = True --perform the linear regression calculation  
          WeightedLinearCorr x2, y2, Nw, SigRho2, SlopeW[i], InterW[i], MswdW[i],...   
            ProbW[i], SigmaSlopeW[i], SigmaInterW[i], CovSlopeInterW[i], Bad  
          --Subroutine 'WeightedLinearCorr' documented separately  
        Else --perform the error-weighted average calculation  
          WtdAvCorr y2, SigRho2, Nw, ...  
            InterW[i], SigmaInterW[i], MswdW[i], ProbW[i], True, Bad  
          --Subroutine 'WtdAvCorr' documented separately  
        End If  
    
        If i = 0  
        --If ProbW[0] > 0.1 --this line is Ludwig's original; replaced by next line  
          If ProbW[0] > MinProb --no-rejection calculation is statistically coherent 
            MinIndex = 0  
            MinMSWD = MswdW[0]  
            Exit For --no need to trial sequential rejections 
          End If  
          
        --MaxProb = Prob[0] --this line is Ludwig's original; replaced by next line  
          MaxProb = ProbW[0]   
        End If  
      Next i  
    
      If MinIndex = 0 --no-rejection calculation is statistically coherent  
        Exit Do  
      End If  
    
      MinIndex = 0 --no-rejection calculation 'best' until proven otherwise  
      MinMSWD = MswdW[0]  
  
      For i = 1 To N  
        MswdRat = MswdW[i] / max( 1E-32, MswdW[0] )
        --Three criteria must be met for a rejection to be permitted:  
   
        If MswdRat < MswdRatToler And MswdW[i] < MinMSWD And ProbW[i] > MinProb  
          Rej(i) = True  
          WLrej = 1 + WLrej  
          MinIndex = i  
          MaxProb = ProbW[i]  
          MinMSWD = MswdW[i]  
        End If  
      Next i  
    
      Pass = 1 + Pass  

      If Pass > 0 And (MinIndex = 0 Or Pass = MaxRej Or MaxProb > 0.1)  
        --MinIndex = 0 means EITHER the no-rejection calculation is coherent OR  
        --no single rejection yields enough improvement to be justified.  
        --Pass = MaxRej means the rejection 'ceiling' has been reached.  
        --MaxProb > 0.1 means statistical coherence has been achieved, EITHER  
        --via no-rejection calculation OR within permitted number of rejections.
    
        Exit Do  
      End If  
      
      --If a rejection IS permitted BUT rejection 'ceiling' not yet reached  
      --AND statistical coherence not yet achieved, try another rejection:  

      DeletePoint LinReg, N, y1, y2, SigRho1, SigRho2, MinIndex, x1, x2  
      N = N - 1  
        
      --Redefine as vectors of length N (addressed 1 to N): x1, y1 
      --Redefine as vectors of length N + 1 (addressed 0 to N): Prob, Xbar  
      --Redefine as an array of size N x N (addressed [1 to N, 1 to N] ): SigRho1  
    
      For i = 1 To N
        y1[i] = y2[i]  
    
        If LinReg = True  
          x1[i] = x2[i]  
        End If  
      
        For j = 1 To N - 1
          SigRho1[i, j] = SigRho2[i, j]
        Next j  
      Next i  
    
    Loop  
  
Assign values obtained from EITHER the WeightedLinearCorr OR the WtdAvCorr subroutine, as follows:  
  
    Intercept = InterW(MinIndex)  
    SigmaIntercept = SigmaInterW(MinIndex)  
    MSWD = MswdW(MinIndex)  
    Probfit = ProbW(MinIndex)    
  
    If LinReg = True And MinIndex > 0 --need to check WHY only when MinIndex > 0
      Slope = SlopeW(MinIndex)  
      SigmaSlope = SigmaSlopeW(MinIndex)  
      CovSlopeInter = CovSlopeInterW(MinIndex)  
    End If  
    
    If Probfit < 0.05  
      SigmaIntercept = SigmaIntercept * sqrt(MSWD)  
    
      If LinReg = True  
        SigmaSlope = SigmaSlope * sqrt(MSWD)  
      End If  
    
    End If

    End Sub
***