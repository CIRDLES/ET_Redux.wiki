## SQUID 2.50 Sub: FormulaEval 
_[The following is a generalised subroutine, called within Sub EqnInterp by SQUID 2.50 with respect to several different equations during a 'typical' data-reduction. As such, the inputs and outputs of the subroutine have generalised names. The identities of the specific inputs and outputs are defined when the subroutine is called.]_

The subroutine takes a text-string written as an 'Excel-formatted' equation, including a prescribed format for referencing 'ratios of interest' (square brackets surrounding double-quotes: e.g. ["206/270"] if the specified equation intends to make use of that ratio). This algebraic expression is then evaluated **numerically**, with the Value obtained by re-interpolating the Dodson-interpolated values of each of the constituent isotopic ratios to the time-stamp corresponding to the grand mean of all the isotopic ratios involved in the equation. But of broader interest to the SHRIMP community is the generation of an associated fractional Error (expressed to users as a percentage), derived by perturbing in turn each of the fractional error of the individual (unduplicated) peak-heights used in the equation. The arithmetic of this peak-perturbation process has never previously been elucidated publicly.  
  
Note that this routine appears within the 'WorksheetUtils' group of modules in SQUID, and much of its workings are specific and peculiar to Excel and VBA. To a significant extent, I have documented this code anyway, to try and give a sense of the behaviour that might require replication in Java. However, where the VBA code invokes additional subroutines and functions that are complex and (in my view) peripheral to what we are trying to do, I have skipped over them. These 'skip-overs' are flagged at each occurrence in the explanation below, so that they can be pursued and documented in future should it be necessary. In the meantime, note that the next effect is 'messiness' relating to apparently-unused variables: you won't know whether they are genuinely obsolete, or just 'skipped over' in my treatment below. 
  
### Usage  
  
FormulaEval(Formula, EqNum, ScanNum, PkInterp, PkInterpFerr, EqValTmp, EqFerr)
' PkHts() and PkHtFerr() must be indexed in order of scanning
' Evaluate numerically an algebraic expression
-- input PkHts replaced by PkInterp  
-- input PkHtFerr replaced by PkInterpFerr  
-- output NumericRes replaced by EqValTmp  
-- output NumericFerr replaced by EqFerr  

Const DeltMult = 1.0001, Numerator = 1, Denominator = 2

Dim MTcell As Boolean, GotUnduped As Boolean, b As Boolean, ErColRef() As Boolean
Dim PertF$, LastPertEq$, f0$, PertEq$, s$, tmp$, Form$, tForm$, IsEq As Boolean
Dim Numer$(), Denom$(), ErColRefAddr$(), EqRef$, RefEqNum%, CellAddr$
Dim UnDupPkOrd%, q%, PkOrd%, RatNum%, NdpPk%, MaxConsts%
Dim fDelt#, fVar#, PertVal#, RatVal#(50), Num#(), Den#(), PratVal#()
Dim j%, k%, VarLen%, d1%, d2%, Col1%, Col2%, nt%, Rct%, Nr%, Nrt%, Nrn%
Dim tA As Variant, tB As Variant, tc As Variant, TD As Variant, NumRes As Variant
Dim TestCell As Range, RatCt%
  
### Mandatory variables  
**Formula**: This is a text-string specifying the equation to be evaluated, in 'Excel format' and with specific syntax wherever a 'ratio of interest' is to be employed (e.g. ["206/238"] when the isotopic ratio 206/238 is included in the equation). Specific examples of text-strings representing Excel-format equations to be evaluated via FormulaEval include:
  
    =ln(["254/238"])  
    =ln(["206/238"])  
    =["206/238"]/["254/238"]^2
    =["238/196"]/["254/238"]^0.66  
    =(0.03446*["254/238"]+0.868)*["248/254"]
  
**EqNum**: Integer defining the index-number of the equation to be evaluated, as an input. In 'U-Pb geochronology' mode, the candidate values span -4 to -1 ('Special U-Pb equations'), and then 1 to 50 ('General equations'), as per the originating subroutine EqnInterp. Negative indices corresponding to specific 'Special U-Pb equations' as follows:  
  
-4 = expression for element concentration (optional, and our initial 2016-17 SQUID replication caters for U only, with no option for Th);  
-3 = expression for 232Th/238U (optional, although this is the only way 232Th/238U can be defined in our initial 2016-17 SQUID replication, because we will not be covering dual 206Pb/238U-208Pb/232Th calibration in the initial instance);  
-2 = expression for 208Pb/232Th if evaluated directly via calibration (this equation is not applicable in our initial 2016-17 SQUID replication);  
-1 = expression for 206Pb/238U (mandatory in our initial 2016-17 SQUID replication).  
  
Positive EqNum values refer to the 'Index' numbers used in the user-defined Task equations. For context, the five specific examples above are re-cited below with their real EqNum values:  
  
    =ln(["254/238"]) has EqNum = 1  
    =ln(["206/238"]) has EqNum = 2  
    =["206/238"]/["254/238"]^2 has EqNum = -1
    =["238/196"]/["254/238"]^0.66 has EqNum = -4  
    =(0.03446*["254/238"]+0.868)*["248/254"] has EqNum = -3
   
**ScanNum**: Integer between 1 and sIndx (as defined in the originating subroutine EqnInterp), defining the index-number of the scan (for use in addressing the associated arrays PkInterp and PkInterpFerr), as an input.  
  
**PkInterp**: Array of size sIndx x Nspecies (addressed [1 to sIndx, 1 to Nspecies]), as defined by the originating subroutine EqnInterp, corresponding to interpolated ion-count peak-height values (counts/second), as an input.   
  
**PkInterpFerr**: Array of size sIndx x Nspecies (addressed [1 to sIndx, 1 to Nspecies]), as defined by the originating subroutine EqnInterp, corresponding to the fractional errors of the interpolated ion-count peak-height values (counts/second), as an input.  
  
**EqValTmp**: The scan-specific calculated value of the numerically-evaluated algebraic expression, as an output.  
  
**EqFerr**: The scan-specific calculated 1-sigma fractional error of EqValTmp, as an output.  
  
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
  
The final step is to assemble outputs EqTime, EqVal and AbsErr, and to define SigRho as input for the use of subroutine WtdLinCorr and its sub-subroutines:  
  
    If InterpEqCt > 0  
      ReDim Preserve EqTime[InterpEqCt], EqVal[1 To InterpEqCt], AbsErr[1 To InterpEqCt]
      ReDim SigRho[1 To InterpEqCt, 1 To InterpEqCt]

      For i = 1 To InterpEqCt
        SigRho[i, i] = AbsErr[i]
    
        If i > 1 --Approximate kluge for correlation coefficients
          SigRho[i, i - 1] = 0.25  
          SigRho[i - 1, i] = 0.25  
        End If  
      Next i
  
      If InterpEqCt = 1  
        MeanEq = EqVal(1)  
        EqValFerr = FractErr(1)  
      
      ElseIf InterpEqCt > 3 And UserLinFits = TRUE    
        WtdLinCorr 2, InterpEqCt, EqVal, SigRho, MSWD, Probfit, NumRej, Intercept,  
                   SigmaIntercept, Bad, Slope, SigmaSlope, CovSlopeInter, EqTime
      
        If Bad = TRUE  
          MeanEq = _[SQUID error-value]_  
          EqValFerr = _[SQUID error-value]_  
          Exit Sub
        End If
    
        MidTime = ( time_stamp_sec[Nscans, Nspecies] + time_stamp_sec[1, 1] ) / 2
        MeanEq = Slope * MidTime + Intercept
        MeanEqSig = sqrt( (MidTime * SigmaSlope) ^ 2 + (SigmaIntercept ^ 2) +  
                         2 * MidTime * CovSlopeInter)
    
      Else
        WtdLinCorr 1, InterpEqCt, EqVal, SigRho, MSWD, Probfit, NumRej, MeanEq,  
                   MeanEqSig, Bad  
               
        If Bad = TRUE  
          MeanEq = _[SQUID error-value]_  
          EqValFerr = _[SQUID error-value]_  
          Exit Sub
        End If
    
      End If
  
      If MeanEq = 0  
        EqValFerr = 1
      Else
        EqValFerr = Abs(MeanEqSig / MeanEq)
      End If
  
    End If

    --Redefine each of EqTime, MeanEq and EqValFerr  
    --as vectors of length InterpEqCt, preserving their contents

    --Define RatEqTime, RatEqVal, RatEqErr as vectors of length  
    --InterpEqCt and write them to the Within-Spot Ratios sheet:  

    For j = 1 to InterpEqCt
      RatEqTime[j] = EqTime[j]  
      RatEqVal[j] = MeanEq[j]  
      RatEqErr[j] = Abs( EqValFerr[j] * MeanEq[j] )  
    Next j  
    
    End Sub
***