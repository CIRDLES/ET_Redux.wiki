## SQUID 2.50 Sub: StdRadiogenicAndAgeCols
 
This subroutine (which is solely **for the Standard**) places, row-by-row, formulae to calculate radiogenic (i.e. corrected for common Pb) ratios for Pb/Pb, Pb/U and Pb/Th in the StandardData sheet.  


### Usage  
  
StdRadiogenicAndAgeCols plaFirstDatRw, plaLastDatRw  
 
  
### Mandatory variable  
**plaFirstDatRw**: Integer index number of the first row containing spot-by-spot data (for the Standard).  
**plaLastDatRw**: Integer index number of the last row containing spot-by-spot data (for the Standard).  

***  
### Definition of variables NEEDS UPDATING  
**Values of type Boolean**  
ShowOverCtCols   
  
**Values of type Integer**  
c, k, kk, plaFirstDatRw  
  
**Values of type String**  
t0, t1, t2, t3, t4, t5   
  
***  
The subroutine starts by setting an address for "SA", which essentially specifies in which column the row-by-row ["206Pb/238U calibr. const."] values will be found. Note that for Perm1, Perm2, and Perm4, this works exactly as would be expected, as a ["206Pb/238U calibr. const."] value is calculated in each of these scenarios. However, Perm3 does not include a direct calculation of ["206Pb/238U calibr. const."], so this code incorporates an (isotopic) "kluge" where 206Pb*/238U is approximated essentially by assuming that it is concordant with 208Pb*/232Th.

Note also that all of this SQUID 2.50 code is predicated on the calculation of **no more than one of each** calibration constant (206Pb*/238U and/or 208Pb*/232Th), because in SQUID 2.50, the index isotope has already been uniquely specified by the user. This means that in due course, some of this code will require additional generalisation, with particular respect to Perm1 and catering for the possibility of 208-corrected data. The following documents the SQUID 2.50 code as written, but also points out gaps to be addressed later:   
   
    If (pbTh = TRUE) and piNumDauPar = 2 --i.e. Perm4
      
      SA = " sA(2) " 
      WtdMnA = " WtdMeanA2 "
      sae = " sAe(2) "
      --because 206/238 is the "secondary" calibr. const. in Perm4
      
    Else --Perm1, Perm2, Perm3
      
      SA = " sA(1) " 
      WtdMnA = " WtdMeanA1 "
      sae = " sAe(1) "
      --because 206/238 is the "primary" calibr. const. in Perm1 and Perm2, and 
      --because for Perm3, 206/238 is being "kluged" using 208/232, which is the 
      --"primary" calibr. const. in Perm3 
    
    End If  
    
    f = plaFirstDatRw
    L = plaLastDatRw  
      
    If piStdPb7U5_4col > 0 --i.e. if column 204corr 207Pb*/235U exists on StandardData

      If (pi204PkOrder > 0) AND (pi207PkOrder > 0) AND (pbHasU = TRUE)  
      --i.e. if mass stations 204Pb AND 207Pb AND at least one U-bearing mass-station
      --(e.g. 238U, 254UO, 270UO2) have ALL been measured, then firstly define the headers:
        
        CFs plHdrRw, piStdPb7U5_4col, "207*|/235", -1 --header for 204corr 207Pb*/235U
        CFs plHdrRw, piStdPb7U5_4eCol, "%err", -1 --header for 204corr 207Pb*/235U %err
        CFs plHdrRw, piStdPb6U8_4col, "206*|/238", -1 --header for 204corr 206Pb*/238U
        CFs plHdrRw, piStdPb6U8_4eCol, "%err", -1 --header for 204corr 206Pb*/238U %err
        CFs plHdrRw, piStdPb7U5Pb6U8_4rhoCol, "err|corr", -1 --header for 204corr error correl.
        
        --Secondly, define (as strings) the cell addresses of the starting-points for
        --placement of expressions:
        
        Rad75 = fsCellAddr(f, piStdPb7U5_4col) --first-row address of 204corr 207Pb*/235U
        Rad75e = fsCellAddr(f, piStdPb7U5_4eCol) --first-row address of 204corr 207Pb*/235U %err
        Rad68 = fsCellAddr(f, piStdPb6U8_4col) --first-row address of 204corr 206Pb*/238U
        Rad68e = fsCellAddr(f, piStdPb6U8_4eCol) --first-row address of 204corr 206Pb*/238U %err
        
      End If
      
    End If
  
    If piStdPb6U8_4col > 0 --i.e. if column 204corr 206Pb*/238U exists on StandardData
      
      If (pbTh = TRUE) AND (piNumDauPar = 1) --i.e. Perm3
        
        q = "StdThPbRatio"
      
      Else --i.e. Perm1, Perm2, Perm4
        
        q = "StdUPbRatio"
       
      End If
      
      s = "=" & SA & "/" & WtdMnA & "*" & q      ' 206*/238
      p = "=1/" & Rad68        ' 238/206*
  PlaceFormulae s, f, piStdPb6U8_4col, L
  
  ' The following line places formula for ["206*/238 %err"], but contains a bug!
  
  ' PlaceFormulae "= sAe(1) ", f, 1 + piStdPb6U8_4col, L ' Ludwig original
  PlaceFormulae "= sAe(j) ", f, 1 + piStdPb6U8_4col, L 'Bodorkos 2018-07-02 NO, REVISIT VBA
  
  ' When primary D/P ratio = 208/232 and piNumDauPar = 2 (i.e. 206/238 calculated directly
  ' as secondary ratio), corresponding to Perm4, Ludwig's original specifies ["206*/238"]
  ' correctly, but incorrectly equates ["206*/238 %err"] with the %err of the 208/232 calibr.
  ' const. This is obviously incorrect: instead, ["206*/238 %err"] should be equated with the
  ' %err of the 206/238 calibr. const. Easily fixed using the value of j calculated near the
  ' beginning of subroutine StdRadiogenicAndAgeCols.
  
End If


t0 = "=( ["207/206"] / ["204/206"] - sComm_74 ) / ( 1 / ["204/206"] - sComm_64 )"  
      
      --Then place this formula in column ["4-corr207Pb/206Pb"] on StandardData:
      PlaceFormulae t0, plaFirstDatRw, piStdPb76_4Col, plaLastDatRw
      
      --Now calculate the associated %err:
      t1 = "( ( ["207/206"] * ["207/206%err"] )^2 + 
           ( ["204/206"] * ( ["4-corr207Pb/206Pb"] * sComm_64 - sComm_74) * ["204/206%err"] )^2 )"
      t2 = "( ["207/206"] - ["204/206"] * sComm_74 )^2"
      t3 = "=sqrt( t1 / t2 )"
      
      --Then place this formula in column ["4-corr207Pb/206Pb%err"] on StandardData:
      PlaceFormulae t3, plaFirstDatRw, piStdPb76_4eCol, plaLastDatRw
      
      --Now invoke LudwigLibrary functions to calculate associated age and error:  
      t4 = "=AgePb76( ["4-corr207Pb/206Pb"] )"
      
      --Then place this formula in column ["4-corr207Pb/206Pbage"] on StandardData:
      PlaceFormulae t4, plaFirstDatRw, piaAgePb76_4Col, plaLastDatRw
    
      --Convert ["4-corr207Pb/206Pb%err"] to absolute, to calculate age error:
      t5 = "=AgeErPb76( ["4-corr207Pb/206Pb"] , ["4-corr207Pb/206Pb"] * ["4-corr207Pb/206Pb%err"] / 100 )"
      
      --Then place this formula in column ["4-corr207Pb/206Pbage±1sigma"] on StandardData:
      PlaceFormulae t5, plaFirstDatRw, piaAgePb76_4eCol, plaLastDatRw
  
    End If

The second part of the subroutine calculates the various biweight means, for the range of columns for which they are relevant. In practice, the "entry" Boolean is always TRUE, because Ludwig set the nominally user-defined Boolean ShowOverCtCols to TRUE, and then removed the relevant check-box from the user form! Note that a possibly unintended consequence of "locking in" this Boolean is that it formally requires **all* SQUID 2.50 U-Pb Geochronology Tasks to include 204Pb in the list of mass-stations.  
  
__(There will come a time when it is necessary for us to formally assess the absolute minimum mass-stations in order to perform U-Pb (or Th-Pb) geochronology in SQUID 3.0. My feeling is that the absolute minimum lists are as follows:  
  
* 206Pb/238U: 206Pb, 238U (or a proxy thereof), and ONE OF (204Pb or 207Pb)  
* 208Pb/232Th: 208Pb, 232Th (or a proxy thereof), and ONE OF (204Pb or 207Pb)  
  
At present, SQUID 2.50 enforces "BOTH OF". Certainly the "alternate" daughter-isotope (i.e. 208Pb for U-Pb, 206Pb for Th-Pb) should be optional, and probably Background should be optional too (even though including 204Pb in a run-table without including Background would be terrible practice. Something to revisit later, and the stakes are relatively low: it doesn't really matter exactly what the 'bare bones' list of mass-stations is, as long as we warn SQUID 3.0 users up-front... it would be an improvement on SQUID 2.50!)__  

The subroutine proceeds:  

    If ShowOverCtCols = TRUE OR piaAgePb76_4Col[1] > 0 --i.e. if StandardData contains ["4-corr207Pb/206Pbage"]  
    
      If piaOverCts4Col[7] > 0 Or piaOverCts4Col[8] > 0 Or piaAgePb76_4Col[1] > 0  
      --i.e. if ANY of the columns ["204overcts/sec(fr. 207)"], ["204overcts/sec(fr. 208)"],  
      --["4-corr207Pb/206Pbage"] exist on the StandardData sheet, then define the extent of calculations  
      --to be performed:  
      
        If ShowOverCtCols = TRUE  
          kk = 1
        Else  
          kk = 5  
        End If

        For k = kk To 5
    
          Select Case k --all column-indices refer to StandardData sheet:
            Case 1: c = piaOverCts4Col[7] --index for ["204overcts/sec(fr. 207)"]
            Case 2: c = piaOverCts4Col[8] --index for ["204overcts/sec(fr. 208)"]
            Case 3: c = piacorrAdeltCol[7] --index for ["7-corr206Pb/238Uconst.delta%"]
            Case 4: c = piacorrAdeltCol[8] --index for ["8-corr206Pb/238Uconst.delta%"]
            Case 5: c = piaAgePb76_4Col[1] --index for ["4-corr207Pb/206Pbage"]
          End Select
      
          If c > 0  
          
            --Define Range bw as 3 x 1, with the first row immediately following analytical data:
            Set bw = frSr(1 + plaLastDatRw, c, 3 + plaLastDatRw) --sets Range bw = 3 rows by 1 col  

            --Invoke LudwigLibrary function Biweight (tuning 9) on the data in the column above bw.
            --Note that for k = 3 or 4, the values in this range have not yet been calculated!
            bw.FormulaArray = "=Biweight(" & frSr(plaFirstDatRw, c, plaLastDatRw).Address & ",9)"
        
            --Finally, add Names (and explanatory Notes) to result-cells. These are relevant because  
            --the Names can be used in Task-expressions, and the Notes matter because the columns are  
            --quite abstract concepts for non-SHRIMP geochronologists (as well as SHRIMP beginners):  
        
            --Note that I have recast the following If to make it longer but more transparent:

            If k = 1  
              t1 = "StandardData!Pb204OverCts7corr"
              AddName t1, TRUE, 1 + plaLastDatRw, c --Name for the Biweight Value element
              t2 = "StandardData!Pb204OverCts7corrEr"
              AddName t2, TRUE, 3 + plaLastDatRw, c --Name for the Biweight 95% conf. element
              t3 = "Robust avg 204 overcts assuming 206Pb/238U-207Pb/235U age concordance"
            ElseIf k = 2  
              t1 = "StandardData!Pb204OverCts8corr"
              AddName t1, TRUE, 1 + plaLastDatRw, c --Name for the Biweight Value element
              t2 = "StandardData!Pb204OverCts8corrEr"
              AddName t2, TRUE, 3 + plaLastDatRw, c --Name for the Biweight 95% conf. element
              t3 = "Robust avg 204 overcts assuming 206Pb/238U-208Pb/232Th age concordance"
            ElseIf k = 3  
              t1 = "OverCtsDeltaP7corr"
              AddName t1, TRUE, 1 + plaLastDatRw, c --Name for the Biweight Value element
              t2 = "OverCtsDeltaP7corrEr"
              AddName t2, TRUE, 3 + plaLastDatRw, c --Name for the Biweight 95% conf. element
              t3 = "Robust avg of diff. between 207-corr. and 204-corr. calibr. const."
            ElseIf k = 4  
              t1 = "OverCtsDeltaP8corr"
              AddName t1, TRUE, 1 + plaLastDatRw, c --Name for the Biweight Value element
              t2 = "OverCtsDeltaP8corrEr"
              AddName t2, TRUE, 3 + plaLastDatRw, c --Name for the Biweight 95% conf. element
              t3 = "Robust avg of diff. between 208-corr. and 204-corr. calibr. const."
            Else --interestingly, SQUID 2.50 does not assign Names (t1, t2) to the Biweight 
              --elements calculated for the ["4-corr207Pb/206Pbage"] column. Probably an oversight!
              t3 = "Robust average of 204-corrected 207/206 age"
            End If --k = 1 to 5
              
            --Now VBA function "Note" to add text t3 as Comment on the Biweight Value element:
            Note 1 + plaLastDatRw, c, t3  
        
            --Corresponding Comment on the Biweight 95% conf. element is context-sensitive:  
            If k = 3 OR k = 4
              t3 = "95%-conf. error in above difference"
            Else  
              t3 = "95%-conf. error in above"
            End If
        
            Note 3 + plaLastDatRw, c, t3  
          
          End If --c > 0
        
        Next k
      
      End If --piaOverCts4Col[7] > 0 Or piaOverCts4Col[8] > 0 Or piaAgePb76_4Col[1] > 0
  
      ClearObj bw 
    
    End If --ShowOverCtCols = TRUE OR piaAgePb76_4Col[1] > 0

    End Sub