## SQUID 2.50: Sub sqConcAge  
  
This subroutine calculates a Concordia Age from the double-precision values in the selected 4-column Tera-Wasserburg range, where the uncertainties on the 238/206 and 207/206 values are 1sigma PERCENTAGE. It can operate either in Automatic mode (Automatic = TRUE, in which case input-rows are auto-rejected until either probability of fit or MSWD becomes acceptable, using a procedure analogous to the previously described FindCoherentGroup) or in Manual mode (Automatic = FALSE, in which case the calculation is attempted solely by reference to the pre-existing rejected/unrejected statuses of the input-rows).  

### Usage
  
sqConcAge(Automatic)  
  
### Optional variables   
**Automatic**: Boolean dictating whether the subroutine should attempt auto-rejection of input-rows in order to meet threshold values for probability of fit or MSWD. Default value is FALSE.

***  
### Definition of variables -- **INCOMPLETE** 
**Values of type Boolean**  
Automatic, b, Bad, NoXY  
    
**Values of type Integer**  
df, i, Nn  
    
**Values of type Double**  
m, s, sw, Sx, w  
      
***  
Start by setting some threshold values, and doing some error-trapping:
  
    MinCprob = 0.1 --Threshold minimum probability of XY-equivalence, and concordance,
    --to be satisfied in order to define success when Automatic = TRUE  

    plHdrRw = flHeaderRow(0) --Set plHdrRow to be column-headers on Grouped-sample sheet

    FindStr "238/206*", , Ccol, plHdrRw, 1 --Find first column containing "238/206*" in
    --plHdrRw, store its index-number as Ccol. As noted in Part 7c, Squid3 should find
    --ALL occurrences of 238/206 in Tera-Wasserburg blocks (uncorrected, 204Pb-corrected, 
    --and 208Pb-corrected) and perform sqConcAge for each occurrence.

    If (Ccol = 0)
    
      Exit Sub
    
    End If --(Ccol = 0)

    If (Automatic = TRUE)

      Set ciN = ActiveCell --what does this do?
      
      --Some error-trapping: not sure of purpose. Maybe to cover pbExtractAgeGroups
      --pbExtractAgeGroups = FALSE? Because if TRUE, pdMinProb and pdMinFract are
      --specified explicitly by user-operated 'spinners' in the 'Group Me' form.

      If (pdMinProb = 0)

        pdMinProb = 0.15 --I think 0.05 would be better, but leave alone at present
      
      End If --(pdMinProb = 0)

      If (pdMinFract = 0) 
        
        pdMinFract = 0.7 --Looks too high, would prefer 0.3, but leave alone for now
      
      End If --(pdMinFract = 0)

      --Now count the number of input-rows beneath the header-row:
      Rw = plHdrRw
  
      Do

        Rw = Rw + 1

        If (Rw > 999) --Too many?
        
          Exit Sub
        
        End If --(Rw > 999)

      Loop Until Cells(Rw, Ccol).Borders(xlEdgeBottom).LineStyle = xlContinuous
      --i.e. Ludwig stops counting rows when he finds the enclosing border at the base
      --of the Tera-Wasserburg column-block! Very fragile, even with Automatic = TRUE!
      
      --Now select the whole Tera-Wasserburg block, as (1 + plHdrRw) = first data-row,
      --Ccol = leftmost T-W column, Rw = gross extent of input-rows, (3 + Ccol) = the
      --3 columns to the right of Ccol, containing the relevant data:

      frSr(1 + plHdrRw, Ccol, Rw, 3 + Ccol).Select --this becomes "Selection"

      Selection.Font.Strikethrough = FALSE --Removes any Strikethrough (i.e. rejections)
      --that might have been in place before this point; essentially ensures that when
      --Automatic = TRUE, calculations start from "none rejected".
  
    Else --i.e. (Automatic = FALSE), covering manual trigger (i.e. Redo) of ConcordiaAge
    --In this scenario, a manual Selection will already exist (albeit potentially 
    --non-contiguous rows, as permitted by Excel using Ctrl-click). So the nested For
    --below simply checks the selected Area(s) for "column geography", because these
    --still need to precisely encompass Ccol to (3 + Ccol). 

      With Selection ' Can select ANY cells in the radiogenic T-W range.
  
        For Area = 1 To .Areas.Count --number of non-contiguous blocks
    
          For Col = .Areas(Area).Column To 
                      ( .Areas(Area).Column + .Areas(Area).Columns.Count - 1 )
      
            If (Col < Ccol) OR (Col > (3 + Ccol)) 

              s = "You must select one or more rows from the 4 radiogenic 
                      Tera-Wasserburg concordia columns"

              MsgBox s, , pscSq --SQUID-branded message-box with OK button

              Exit Sub

            End If --(Col < Ccol) OR (Col > (3 + Ccol)) 
        
          Next Col
      
        Next Area
    
      End With

    End If --(Automatic = TRUE)

Having confirmed the selection and column-geography, the next step is to inspect all the cells for Strikethrough (i.e. evidence of rejection), and build vectors X, Xerr, Y, Yerr. X and Y are input 238/206 and 207/206 from rows in which **NO** cells are rejected, and Xerr and Yerr are their (converted) 1sigma **ABSOLUTE** uncertainties (go figure!): 

    Do
      
      N = 0
      With Selection
  
        For Area = 1 To .Areas.Count
    
          --Check each cell for non-numeric, Strikethrough, or zero in key columns:
          For Rw = .Areas(Area).Row To 
                     ( .Areas(Area).Row + .Areas(Area).Rows.Count - 1 )

            b = TRUE 
        
            For Col = Ccol To (3 + Ccol)

              Set tObj = Cells[Rw, Col] --makes each Cell a Range for checking

              If (IsNumeric(tObj) = FALSE) OR (tObj.Font.Strikethrough = TRUE) OR
                 (tObj.Value = 0)

                b = FALSE
                Exit For
                
              End If --(IsNumeric(tObj) = FALSE) OR (tObj.Font.Strikethrough = TRUE)
                     --OR (tObj.Value = 0)
              
            Next Col
        
            If (b = TRUE) --then the row-data are valid and unrejected

              N = 1 + N
              ReDim Preserve X[1 To N], Y[1 To N], Xerr[1 To N], Yerr[1 To N]

              X[N] = Cells[Rw, Ccol] --238U/206Pb ratio-value
              Y[N] = Cells[Rw, 2 + Ccol] --207Pb/206Pb ratio-value
              
              --Now convert the respect PERCENTAGE input-errors to ABSOLUTE:
              Xerr[N] = Cells[Rw, 1 + Ccol] * X[N] / 100 --238/206 error as ABS
              Yerr[N] = Cells[Rw, 3 + Ccol] * Y[N] / 100 --207/206 error as ABS
        
            End If --(b = TRUE)

          Next Rw
      
        Next Area
    
      End With
      
      If (N < 1) --no need to continue
      
        Exit Sub
        
      End If --(N < 1)
  
      If (n0 = 0)
       
        n0 = N
      
      End If --(n0 = 0)
      
      --Now build the array-input Pts to WtdXYmean:
      ReDim Pts[1 To N, 1 To 5]
  
      For PtNum = 1 To N
      
        Pts[PtNum, 1] = X[PtNum]
        Pts[PtNum, 2] = Xerr[PtNum]
        Pts[PtNum, 3] = Y[PtNum]
        Pts[PtNum, 4] = Yerr[PtNum]
        Pts[PtNum, 5] = 0 --Ludwig ignores error-correlations in Tera-Wasserburg data

      Next PtNum
      
      --Then do it! (Function/subroutine documented in LudwigLibrary)
      WtdXYmean Pts, N, Xbar, Ybar, SumsXY, ErrX, ErrY, RhoXY, Bad

      df = 2 * (N - 1)
  
      If (df > 0)
      
        MSWD = SumsXY / df
        Prob = ChiSquare(MSWD, df)
      
      Else --i.e. N = 1
  
        MSWD = 0
        Prob = 1
        
      End If --(df > 0)
  
If Manual Or (Prob >= MinCprob Or MSWD <= 1.4) Then Exit Do
  If N = 1 Then ciN.Select: Exit Sub
  
  If ((N - 1) / n0) < pdMinFract Or Bad Then
    Selection.Font.Strikethrough = False
    ciN.Select: NoXY = True: Exit Do
  End If
  
  MaxRsd = 0 ' Trim point with highest wtd-resid
  
  For PtNum = 1 To N
  
    If Yf.WtdResid(PtNum) = 0 Or Yf.WtdResid(PtNum) > MaxRsd Then
      With Selection ' Find which row this is
        Col = .Column
        
        For Rw = .Row To .Row + .Rows.Count - 1
        
          If IsNumeric(Cells(Rw, Col)) And IsNumeric(Cells(Rw, 2 + Col)) Then
          
            If Cells(Rw, Col) = X(PtNum) And Cells(Rw, 2 + Col) = Y(PtNum) Then
              
              ' Don't reject twice
              If Not frSr(Rw, Col, Rw, 3 + Col).Font.Strikethrough Then
                MaxRsd = Yf.WtdResid(PtNum): MaxRind = PtNum
              End If
              
              Exit For
            Else
              MaxRsd = Yf.WtdResid(PtNum): MaxRind = PtNum
              Exit For
            End If
            
          End If
          
        Next Rw
        
      End With
    End If
    
  Next PtNum
  
  b = False ' Find the new rejected point
  With Selection
    Col = .Column
    
    For Rw = .Row To .Row + .Rows.Count - 1
    
      If IsNumeric(Cells(Rw, Col)) And IsNumeric(Cells(Rw, 2 + Col)) Then
      
        If Cells(Rw, Col) = X(MaxRind) And Cells(Rw, 2 + Col) = Y(MaxRind) Then
        
          If Not frSr(Rw, Col, Rw, 3 + Col).Font.Strikethrough Then
            frSr(Rw, Col, Rw, 3 + Col).Font.Strikethrough = True: b = True
            Exit For
          End If
          
        End If
        
      End If
      
    Next Rw
    
  End With
  If Not b Then Exit Do
Loop