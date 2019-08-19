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
  
    ReDim X(1 To ArN), Xerr(1 To ArN), rX(1 To ArN), RxE(1 To ArN), vOK(1 To ArN) 

Then he rechecks the addresses of the header-rows, the first data-row and the last data-row on each of the StandardData and SampleData sheets (because they do have different addresses in Excel), using "-Std" as a numeric index to discriminate between the two cases. (std is a Boolena, but in VBA, TRUE = -1 and FALSE = 0; Ludwig exploits this logical-numerical relationship for array-addressing and even arithmetic in some places, even though my understanding is that this is not good practice!). He also finds and sets the cell-range 'Hours' corresponding to the input ExtractGroup range, by searching the header-row for the string "Hours", and selecting the vector directly beneath.
  
    HdrRowGrp = flHeaderRow[-Std]
    FirstGrpDatRw = plaFirstDatRw[-Std]
    LastGrpDatRw = plaLastDatRw[-Std]
    
    FindStr "Hours", , piHoursCol, HdrRowGrp 
    --piHoursCol = index of column hosting string "Hours"

    Set Hours = frSr(FirstGrpDatRw, piHoursCol, LastGrpDatRw)
    --Defines Hours as the cell-range in beneath string "Hours", corresponding to full
    --range of ExtractGroup input data-rows.

