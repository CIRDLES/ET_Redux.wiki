## SQUID 2.50 Sub: ExtractGroup
 
**This documentation has been (temporarily) abandoned incomplete as of 2018-04-27, because it is not clear what effect (if any) these calculations can have on calibration constants. This subroutine and it's sub-subroutines will be revisited at the time it becomes necessary to deal with Grouping of Sample analyses**.  
  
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
  
Now populate the arrays rX and RxE (or X and Xerr), as well as vOK, according to the Boolean inputs of ExtractGroup, as well as the presence of numeric data in the 'values' and 'errors' columns of range t:  
  
    N = ArN
    
    If RedoOnly = TRUE Or StdCalc = TRUE
  
      SetArrayVal TRUE, vOK 
      --simply sets all elements of VOK to value TRUE
      
    Else

      For i = 1 To ArN
        
        tB = TRUE
        vOK[i] = FALSE
    
        For j = 1 To 2
          tB = tB And ( IsEmpty(t[i, j]) = FALSE And IsNumeric(t[i, j] = TRUE )
        Next j
    
        If tB = TRUE
          k = 1 + k
      
          If StdCalc = TRUE
            rX[k] = t[i, 1]
            RxE[k] = t[i, 2]
          Else
            X[k] = t[i, 1]
            Xerr[k] = t[i, 2]
          End If
      
          vOK[i] = TRUE
        End If
    
      Next i
  
      Nn = k
      BadCt = N - Nn
      OkCt = Nn
      
    End If

    If N < 2 --should come immediately after "N = ArN", surely!
      Exit Sub
    End If
  
How the code proceeds depends on what it is trying to do. If StdCalc = TRUE, then the business of identifying and rejecting outliers is covered elsewhere (i.e. in WtdmeanAcalc), and if RedoOnly = TRUE, then an attempt at extracting a group has already been made, and the code is merely assessing the effect of modifications manually applied by the user (i.e. rejections/unrejections defined by the presence/absence of Strikethrough font) since the last ExtractGroup attempt.  
  
    If RedoOnly = TRUE Or StdCalc = TRUE
      Nn = 0
      j = 0
      k = 0
      ReDim rX[1 To ArN] --values column, for Stds
  
      For i = 1 To ArN
        
        Set Tt = t[i, 1] 
        --range Tt is the 'value', row-by-row, in range t
    
        If Len(Tt.Text) > 0 And IsNumeric(Tt) = TRUE And Val(Tt) > 0
      
          If Tt.Font.Strikethrough = FALSE And fbIsNumber(Tt.Text) = TRUE
            Nn = 1 + Nn
            rX[Nn] = Tt
            RxE[Nn] = t[i, 2] / 100 * Tt
          End If
             
        End If
    
      Next i
  
      OkCt = Nn
      BadCt = ArN - OkCt
  
    ElseIf StdCalc = FALSE
      
      FindCoherentGroup N, Nn, BadCt, BadRwIndx, X(), Xerr(), rX(), 
         RxE(), Mean, MeanErr, MSWD, Prob, Mprob, pdMinFract, OkVal
      --subroutine to be documented separately
          
      If OkVal = FALSE
        CFs LastGrpDatRw + 2, arc, "No coherent age group"
        --place string "No coherent age group" in the 'values' column,
        --two rows below the final row of the input range.
        
        Exit Sub
      End If
  
    Else --i.e. StdCalc = TRUE And RedoOnly = FALSE
      
      If Nn > 2
        OkVal = TRUE
      Else
        OkVal = FALSE
      End If
      
    End If
  
There follows a block of text aimed primarily at formatting (I think). Picking it up again at the point where a ±2sigma (absolute) error-column is inserted adjacent to (and to the right of) the ±1sigma (absolute) error column:  
  
**Code documentation temporarily abandoned at this point 2018-04-27**  
  
    If StdCalc = TRUE
      
      Er2SigCol = 4 + t.Column 
      --4 columns to the right of the calib. const. 'values' column, because
      --the intervening columns are calib. const. %err, Age (Ma), and 
      --Age (Ma) ±1sigma, and Er2SigCol is the address for Age (Ma) ±2sigma.
      
    Else --all other cases
      
      Er2SigCol = 2 + t.Column 
      --2 columns to the right of the 'values' column, because the only
      --intervening column is ±1sigma, and Er2SigCol is the address for ±2sigma.

    End If
    
    If RedoOnly = FALSE And StdCalc = FALSE And Cells[HdrRowGrp, Er2SigCol] <> ""
      
      For i = FirstGrpDatRw  To LastGrpDatRw
        Cells[i, Er2SigCol] = "=2*" & Cells[i, Er2SigCol - 1].Address(0, 0)
      Next i
      
    End If
    
    If Nn = 0
      MsgBox "Can't reduce this data."
      End
    End If
    
    OkCt = 0
    BadCt0 = BadCt
    BadCt = 0
    Tct = t.Rows.Count --can't see how this differs from ArN
    
    If BadCt0 > 0 
      ReDim TmpBadRwIndx[1 To BadCt0]
    End If
    
    NokGrps = 0
    NbadGrps = 0
    StartNewGrp = FALSE
    
    For j = 1 To Tct
      
      OkCt0 = OkCt
  
      For i = 1 To UBound(rX) --i.e. length (rX)

        Set Tt = t[j, 1]
        
        If IsNumber(Tt.Text) = TRUE And Tt.Font.Strikethrough = FALSE
    
          If Tt <> 0 And Tt = rX[i] 
            
            Set Ra1 = Tt[1, 0]
            Set Ra4 = Tt[1, 1]
            Set Ra5 = Tt[1, 2]

            If StdCalc = TRUE
              Set Ra2 = Tt[1, 3]
              Set Ra3 = Tt[1, 5]
            Else
              Set Ra2 = Tt[1, 1]
              Set Ra3 = Tt[1, 3]
            End If

            Set Ra6 = Range(Ra4, Ra5)
            Set Ra7 = Range(Ra1, Ra4)
            Set ur1 = Union(Ra1, Ra2)

            With Ra6
              .Font.Strikethrough = False
            End With
            
            OkCt = 1 + OkCt
            OK[OkCt] = rX[i]
            OKrwIndx[OkCt] = j
        
            If StdCalc = TRUE
              OkVals[OkCt, 1] = Ra1
              OkVals[OkCt, 2] = Ra4
              OkErrVals[OkCt] = Ra5 --1sigma absolute errors
            End If
        
            OkAgeVals[OkCt, 1] = Ra1
            OkAgeVals[OkCt, 2] = Ra2
            OkAgeErrVals[OkCt] = Ra3 --2sigma absolute errors
        
            If OkCt = 1
              NokGrps = 1
              ReDim OkAgeAddr[1 To 1], OkAgeErAddr[1 To 1], OkBreak[1 To 1]
              Set OKspots = Ra7
              Set OkErrs = Ra5
              Set OkAge = ur1
              Set OkAgeErrs = Ra3
            ElseIf StartNewGrp = TRUE
              NokGrps = 1 + NokGrps
              ReDim Preserve OkAgeAddr[1 To NokGrps], OkAgeErAddr[1 To NokGrps],
                OkBreak[1 To NokGrps]
              StartNewGrp = FALSE
              Set OkAge = ur1
              Set OkAgeErrs = Ra3
            Else
              Set OkAge = Union(OkAge, ur1)
              Set OkAgeErrs = Union(OkAgeErrs, Ra3)
            End If
        
            Set OKspots = Union(OKspots, Ra7)
            Set OkErrs = Union(OkErrs, Ra5)
            OkAgeAddr[NokGrps] = OkAge.Address
            OkAgeErAddr[NokGrps] = OkAgeErrs.Address
            OkBreak[NokGrps] = j
            
            Exit For
          
          End If --Tt <> 0 And Tt = rX[i] 
      
        End If --IsNumber(Tt.Text) = TRUE And Tt.Font.Strikethrough = FALSE
    
      Next i
  
      If OkCt = OkCt0 
        BadCt = 1 + BadCt
        BadRwIndx[BadCt] = j
      End If
  
    Next j
    
    If BadCt > 0
      
      k = Max( BadCt, BadCt0 )

      ReDim Preserve BadRwIndx[1 To k], TmpBadRwIndx[1 To k]
      ReDim TmpBadRwIndx[1 To k]
      
      NbadGrps = 0
      StartNewGrp = FALSE
      
      For i = 1 To BadCt
        TmpBadRwIndx[i] = BadRwIndx[i]
      Next i
      
      k = 0
  
      For i = 1 To BadCt
        m = TmpBadRwIndx[i]
        
        With Range( t[m, 1], t[m, 2] )
          .Font.Strikethrough = True
          .Interior.Color = vbYellow
        End With
        
        Set Tt = t[m, 1]
    
        If IsNumber(Tt.Text) = TRUE
    
          If Val(Tt) <> 0 
            k = 1 + k
            
            Set Ra1 = Tt(1, 0)
            
            If StdCalc = TRUE
              Set Ra2 = Tt[1, 3]
              Set Ra3 = Tt[1, 5]
            Else
              Set Ra2 = Tt[1, 1]
              Set Ra3 = Tt[1, 3]
            End If

            Set Ra7 = Union(Ra1, Ra2)
        
            BadRwIndx[k] = m
            BadAgeVals[k, 1] = Ra1
            BadAgeVals[k, 2] = Ra2
            BadAgeErrVals[k] = Ra3
        
            If k = 1
              NbadGrps = 1
              ReDim BadAgeAddr[1 To 1], BadAgeErAddr[1 To 1], BadBreak[1 To 1]
              
              Set BadAge = Ra7
              Set BadAgeErrs = Ra3
        
            ElseIf StartNewGrp = TRUE
              NbadGrps = 1 + NbadGrps
              ReDim Preserve BadAgeAddr[1 To NbadGrps], BadAgeErAddr[1 To NbadGrps],
                BadBreak[1 To NbadGrps]
              
              StartNewGrp = TRUE
              Set BadAge = Ra7
              Set BadAgeErrs = Ra3
            
            Else
              Set BadAge = Union(BadAge, Ra7)
              Set BadAgeErrs = Union(BadAgeErrs, Ra3)
            
            End If
        
            BadAgeAddr[NbadGrps] = BadAge.Address
            BadAgeErAddr[NbadGrps] = BadAgeErrs.Address
            BadBreak[NbadGrps] = m
            
          End If --Val(Tt) <> 0
      
        End If --IsNumber(Tt.Text) = TRUE
    
      Next i
  
      BadCt = k
      
      If NbadGrps > 0
        
        If BadBreak[NbadGrps] = 0 
          BadBreak[NbadGrps] = m
        End If
        
      End If
      
      If BadCt > 0
        ReDim Preserve BadRwIndx[1 To k]
      End If

    End If --BadCt > 0