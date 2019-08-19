## SHRIMP: Sub ExtractGroup
_[The following is a generalised function, used and reused by SQUID 2.50 on many different occasions during a 'typical' data-reduction. As such, the inputs and outputs of the functions have generalised names. The identities of the specific inputs and outputs are defined when the function is called.]_  

This subroutine co-ordinates the identification of the largest possible subset population for which 

### Usage
  
ExtractGroup(Std, Mprob, t, RedoOnly, StdCalc, AgeResult, TypeCol, DpNum)  
  
### Mandatory variables  
**Std**: A Boolean specifying whether the subroutine has been invoked on a StandardData sheet (TRUE) or not (FALSE). The former case encompasses invocation as part of WtdMeanAcalc; the latter as part of the grouped-sample "Group Me" process.   
  
**Mprob**: Double-precision minimum (threshold) value for probability of equivalence needing to be satisfied as part of the WtdAv calculation. In practice, this is only used for the 'first-pass' calculation in "Group Me", fore Redo and WtdMeanAcalc, it is set to 0.

**t**: In Excel, the 2-column cell-range (in practice, a double-precision array) containing the input values (first column) and uncertainties (second column). No explicit assumptions are made about whether the uncertainties are (1sigma or 2sigma) or (percentage or absolute).  
  
### Optional variables   
**RedoOnly**: A Boolean specifying whether ExtractGroup is being executed as a 'first-pass' on the input cell-range (FALSE), or as a 'refinement' of a first-pass calculation, following user-defined inclusion and exclusions of data-rows (TRUE). Its default value is FALSE.   
  
**StdCalc**: A Boolean specifying whether the subroutine has been invoked on a Reference Materials/StandardData sheet (TRUE) or not (FALSE). In all invocations, its value is set (either explicitly or implicitly) equal to the mandatory Boolean 'Std' above. Its default value is FALSE.  
   
**AgeResult**: Double-precision value of the Age extracted by ExtractGroup (if applicable). Used only for 'first-pass' calculations on grouped-samples via Group Me. No default value.   
  
**TypeCol**: Integer index of the user-specified Group Date Type column (if applicable). Used only for 'first-pass' calculations on grouped-samples via Group Me. No default value.    
  
**DpNum**: Integer index of the daughter-parent pair used for calibration constants in Reference Material context (usually only when Std = TRUE). In other contexts, this variable is named DauParNum, and its values are based on our Perms, as follows:

Perm1 calibration constants: 206Pb/238U = DpNum = 1; 208Pb/232Th = NOT APPLICABLE
Perm2 calibration constants: 206Pb/238U = DpNum = 1; 208Pb/232Th = DpNum = 2
Perm3 calibration constants: 206Pb/238U = NOT APPLICABLE; 208Pb/232Th = 1
Perm4 calibration constants: 206Pb/238U = DpNum = 2; 208Pb/232Th = DpNum = 1
  
***  
### Definition of variables  
**Values of type Boolean**  
NOT YET DONE  
  
***
Noting that this subroutine can be executed in both 'first-pass' and 'redo' mode, it starts with some clean-up:
  
    If IsMissing(AgeResult) = FALSE
      AgeResult = 0
    End If
    
    DoAll = NOT (RedoOnly)
    
    If Std = TRUE --set Dp as string-equivalent of integer DpNum
      Dp = fsS(DpNum) --fsS converts number to string
    Else
      Dp = "" --Excel-speak for NULL-string
    End If

The extents of cell-range t in the source spreadsheet are also captured as index numbers:

    ar1 = t.Row --index number of first row of cell-range t
    ArN = t.Row.Count --number of rows in cell-range t
    ArL = ar1 + ArN - 1 --this calculates index number of last row of cell-range t
    arc = t.Column --index number of first column of cell-range t

Ludwig also checks to see whether the WtdAv being calculated is a 207Pb/206Pb date or not. This matters because other types of date (i.e. 206Pb/238U and 208Pb/232Th) usually need the external error of the Reference material data added in quadrature at the end, whereas a 207Pb/206Pb date does not. Ludwig does this simply by examining the string comprising the column-header immediately above the first column of the two-column array; hopefully Squid3 will be a bit more robust!
    
    If (InStr(Cells(ar1 - 1, arc), fsS("207Pb/206Pb")) > 0)
    --Looks in cell above leftmost column for the specified string. If TRUE then found
    
      Rad76age = TRUE
    
    End If

Next, Ludwig defines vectors of length ArN for the input values and their uncertainties... and he chooses to use different vector-names depending on whether the values are Unknowns (X and Xerr), or Reference Materials (i.e. calibration-constants: rX and RxE). He also defines a fifth vector, vOK, which comprises Booleans as the result of validating each row of the input.
  
    ReDim X[1 To ArN], Xerr[1 To ArN], rX[1 To ArN], RxE[1 To ArN], vOK[1 To ArN] 

Then he rechecks the addresses of the header-rows, the first data-row and the last data-row on each of the StandardData and SampleData sheets (because they do have different addresses in Excel), using "-Std" as a numeric index to discriminate between the two cases. (std is a Boolena, but in VBA, TRUE = -1 and FALSE = 0; Ludwig exploits this logical-numerical relationship for array-addressing and even arithmetic in some places, even though my understanding is that this is not good practice!). He also finds and sets the cell-range 'Hours' corresponding to the input ExtractGroup range, by searching the header-row for the string "Hours", and selecting the vector directly beneath.
  
    HdrRowGrp = flHeaderRow[-Std]
    FirstGrpDatRw = plaFirstDatRw[-Std]
    LastGrpDatRw = plaLastDatRw[-Std]
    
    FindStr "Hours", , piHoursCol, HdrRowGrp 
    --piHoursCol = index of column hosting string "Hours"

    Set Hours = frSr(FirstGrpDatRw, piHoursCol, LastGrpDatRw)
    --Defines Hours as the cell-range in beneath string "Hours", corresponding to full
    --range of ExtractGroup input data-rows.

Next step seems to be validating the input data, and string the validation results in vOK. As far as I can tell, this validation is only enacted on 'first-pass' when Extracting a Group for weighted mean date calculation on unknowns; presumably if it is a maunal Redo of a first-pass calculation, or a calculation on Reference Materials calibration constants, then the input has been pre-validated (either by the subroutine, or by a different one).
  
    k = 0
    N = ArN
    
    If (RedoOnly = TRUE) OR (StdCalc = TRUE)
    
      SetArrayVal TRUE, vOK[] --i.e. set all values of vector vOK to TRUE
      --Presumably these two Booleans indicate data has been pre-validated.
      
    Else

      For i = 1 To ArN
        tB = TRUE
        vOK[i] = FALSE
    
        For j = 1 To 2
          tB = tB AND (IsNumeric(t[i, j] = TRUE) AND (IsEmpty(t[i, j]) = FALSE)
          --IsEmpty seems superfluous?
        Next j
    
        If tB = TRUE --i.e. value and error for input-row both numeric
      
          k = 1 + k
      
          If StdCalc = TRUE --i.e. calculation on Ref Material calibration-constants

            rX[k] = t[i, 1]
            RxE[k] = t[i, 2]

          Else --i.e trying to calculate a weighted mean date for Unknowns
          
            X[k] = t[i, 1]
            Xerr[k] = t[i, 2]
            
          End If --StdCalc = TRUE
      
          vOK[i] = TRUE

        End If --tB = TRUE
    
      Next i
  
      Nn = k
      BadCt = N - Nn
      OkCt = Nn

    End If --(RedoOnly = TRUE) OR (StdCalc = TRUE)

    If N < 2
      Exit Sub --guards against largely non-numeric input-data
    End If

Having siolated the numeric subset of the input data, the next block of code looks repetitive, but it does include inspect of whether Strikethrough font has been applied to any given row of numeric input-data. In SQUID 2.50 and Isoplot, Strikethrough font is the mechanism by which a data-point is marked as being excluded by a calculation; the style can be applied by an automated routine, or can be user-specified manually.
    
    If (RedoOnly = TRUE) OR (StdCalc = TRUE)
    
      Nn = 0
      j = 0
      k = 0
      ReDim rX[1 To ArN] --not sure this is necessary
  
      For i = 1 To ArN
        Set Tt = t[i, 1] --Tt is an Excel cell-range comprising a single cell, but this
        --Set enables access to all the VBA-controllable properties of that cell
    
        If (Len(Tt.Text) > 0) AND (IsNumeric(Tt) = TRUE) --functionally equivalent to
        --the tB-based condition in previous block
    
          If Val(Tt) > 0 AND (Tt.Font.Strikethrough = FALSE) --to avoid divide-by-zero
          --when Tt = 0, and also checks that Tt has not previously been excluded from
          --arithmetical consideration, either automatically or user-manually
      
            Nn = 1 + Nn
            rX[Nn] = Tt
            RxE[Nn] = t[i, 2] * Tt / 100 --renders calibration-constant uncertainties
            --as ABSOLUTE, to unify with weighted mean dates on Unknowns, where the
            --uncertainties are always absolute.
            --NOTE that this code can happen when RedoOnly = TRUE, even when StdCalc =
            --FALSE, which seems very odd to me. In the previous loop, rX and RxE are
            --populated only when StdCalc = TRUE.
        
          End If --Val(Tt) > 0 AND (Tt.Font.Strikethrough = FALSE)
      
        End If --(Len(Tt.Text) > 0) AND (IsNumeric(Tt) = TRUE)
    
      Next i
  
      OkCt = Nn
      BadCt = ArN - OkCt
  
    ElseIf (StdCalc = FALSE) --i.e. when RedoOnly = FALSE and StdCalc = FALSE, then we
    --are dealing with a first-pass calculation of weighted mean dates for an Unknown
    --Grouped-sample, and FindCoherentGroup starts the heavy lifting

      FindCoherentGroup N, Nn, BadCt, BadRwIndx, X[], Xerr[], rX[], RxE[], 
        Mean, MeanErr, MSWD, Prob, Mprob, pdMinFract, OkVal
      --subroutine documented separately
          
      If OkVal = FALSE --as dictated by FindCoherentGroup, then write string:
      --"No coherent age group" 2 rows beneath final data-row, in the first column:

        CFs LastGrpDatRw + 2, arc, "No coherent age group"
        Exit Sub

      End If --OkVal = FALSE
  
    Else --not accessible unless StdCalc = NULL? I think this is superfluous
      
      If Nn > 2
        OkVal = TRUE
      Else
        OkVal = FALSE
      End If --Nn > 2

    End If --(RedoOnly = TRUE) OR (StdCalc = TRUE)