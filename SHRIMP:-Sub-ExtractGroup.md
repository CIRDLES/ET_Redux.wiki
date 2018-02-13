## SQUID 2.50 Sub: ExtractGroup
 
This subroutine extracts a statistically coherent age group (i.e. one with probability of fit >= Mprob), and (in Excel-speak) constructs its range addresses, as well as placing the results on the active sheet. The SQUID 2.50 VBA code also constructs a weighted-average chart inset, but that aspect of its function is not documented here.  

This procedure was probably written long ago; once again, it makes extensive use of Ranges in contexts where newer code-modules, executing similar operations, have explicitly defined and utilised double-precision arrays. VBA code dealing with arrays tends to be much more intelligible than that dealing with spreadsheet-ranges, but the latter is what we've got.  
  
I have documented this subroutine in detail, because it is also invoked when assessing populations of sample/unknown analyses. Its functionality is very useful to analysts trying to extract some sort of "rock age" from a high-n dataset complicated by lots of inherited zircon, Pb loss, etc.  

### Usage  
  
ExtractGroup Std, Mprob, t, RedoOnly, StdCalc, AgeResult, TypeCol, DpNum, Xrange
 
  
### Mandatory variables  
**Std**: Boolean input indicating whether the input to ExtractGroup is from the StandardData sheet or not.  
 
**Mprob**: Double-precision value (0 <= Mprob <= 1) defining the minimum probability-of-fit required to satisfy the test of "statistical coherence" in the extracted group. Mprob = 0.05 is a common setting.   

**t**: The cell-range containing the input data (can be thought of as a double-precision array). I think it usually has two columns: values and uncertainties
  
### Optional variables  
**RedoOnly**: Boolean input indicating whether this invocation of ExtractGroup is being run 'from scratch' (RedoOnly = FALSE), or whether it is a 're-run' of an pre-existing weighted-mean calculation (RedoOnly = TRUE) but aimed at investigating the effect of user-defined rejections and inclusions since the previous time ExtractGroup was run on the input data. **DEFAULT** value = FALSE.
 
**StdCalc**: Boolean input indicating whether this invocation of ExtractGroup is being run on calibration-copnstant value-uncertainty pairs on the StandardData sheet (StdCalc = TRUE) or not. **DEFAULT** value = FALSE. 
  
**AgeResult**: Double-precision output value of the weighted average calculation.  

**TypeCol**: Appears unused in the final implementation of the routine.  

**DpNum**: For StandardData calibration-constants only, an integer value indicating whether ExtractGroup is being invoked for the 'primary' daughter-parent ratio (DpNum = 1) or the alternate ratio (DpNum = 2). **DEFAULT** value = 1.  

**Xrange**: Unused in the final implementation of the routine.  
  
***  
### Definition of variables - NEEDS UPDATING FOR EXTRACTGROUP  
**Values of type Boolean**  
NoReject, NoUPbConstAutoReject, pbCanDriftCorr, pbU, pbTh, [Task]Switch.DirectAltPD   
  
**Values of type Integer**  
c,DauParNum, ErN, h, i, j, LargeErRegN, Npts, Nrej, NtotRej, NumDauPar, r, rw1, rwn  
  
**Values of type Double**  
ExtPerr, ExtPtSigma, Lambda, MedianEr, MSWD, Nmadd, Prob, pscLm2, pscLm8, StdThPbRatio, StdUPbRatio, WtdMean, WtdMeanErr  
  
**Values of type String**  
s, Ele, t1, t2, t4, t5   
  
**Vectors of type Integer**  
LargeErRej, Rejected  
  
**Vectors of type Double**  
Acol, Aecol, Arange, Aerange, ErrVals
  
**Arrays of type Double**  
Adatrange       
  
**Arrays of type Variant/Mixed**  
wW  
  
***  
The function commences with some definitions.    
  
    --Reinitialise AgeResult:
    If fbNIM( AgeResult ) = TRUE --i.e. AgeResult exists   
      AgeResult = 0  
    End If  
    
    --Define Boolean DoAll:
    If RedoOnly = TRUE
      DoAll = FALSE
    Else
      DoAll = TRUE
    End If
    
    --Define string version of DpNum:
    If Std = TRUE
      Dp = fsS(DpNum) --fsS converts double-precision to string
    Else
      Dp = "" --i.e. nothing
    End If  
  
Recalling that the input data t is defined as a single contiguous range (on a spreadsheet), it is necessary to define where on the spreadsheet the range is located, as well as the locations of the important components of the range:  
  
    With t
      ar1 = .Row --address of the FIRST row of the range
      ArN = .Rows.Count --number of rows in the range
      ArL = ar1 + ArN - 1 --derived address of the LAST row of the range
      arc = .Column --address of the LEFT (value/age) column of the range
    End With
  
Ludwig now defines the Boolean Rad76age by searching the cell at [ar1 - 1, arc], which is the cell immediately **above** the top-left cell of the input range, on the off-chance that it is a column-header which contains the text-fragment "207Pb/206Pb". If it does, then Rad76age = TRUE, else it is FALSE.  
  
Next is some addressing of the column-header row, the first row of data and the last row of data on any given worksheet, bearing in mind that the addresses of these rows can differ between the StandardData and SampleData sheets:  
    
    HdrRowGrp = flHeaderRow[-Std]  --recalling Std = TRUE has numeric value -1, FALSE = 0
    FirstGrpDatRw = plaFirstDatRw[-Std]
    LastGrpDatRw = plaLastDatRw[-Std]
    
    --Then define the range Hours, by finding the relevant range on the relevant sheet:
    Set Hours = frSr(FirstGrpDatRw, piHoursCol, LastGrpDatRw)
  
