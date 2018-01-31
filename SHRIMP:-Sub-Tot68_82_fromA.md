## SQUID 2.50 Sub: Tot68_82_fromA 
The subroutine evaluates, on an analysis-by-analysis basis (and for SAMPLE spots only), the total (calibrated) values for **both** 206Pb/238U and 208Pb/232Th, using the values for **both** 206Pb/238U calibration constant and 208Pb/232Th calibration constant, evaluated using the "built-in" expressions specified by Task EqNum = -1 and EqNum = -2.  

Note that this subroutine is not traversed unless Switch.DirectAltPD = TRUE and piNumDauPar = 2 (i.e. it applies to Sample analyses in Perm2 and Perm4 only)

### Usage  
  
Tot68_82_fromA(SpotRow)
  
### Mandatory variables  
**SpotRow**: Index number of the output-row, to which the value calculated by ThUfromFormula is to be written.  
  
***  
### Definition of variables  
**Values of type String**  
t1, t2, t3   
  
**Values of type Integer**  
DpNum, SpotRow, w  
  
**Values of type Double**  
MeanV, MeanVferr   
    
***  
Dim t1$, t2$, t3$, j$, m%, DpNum%, w%

For DpNum = 1 To piNumDauPar
  If (pbU And DpNum = 1) Or (pbTh And DpNum = 2) Then w = 1 Else w = 2
  m = Choose(w, piPb6U8_totCol, piPb8Th2_totCol)
  j = fsS(w)
  t1 = pscStdShtNot & "WtdMeanA" & j
  t2 = "=" & pscStdShtNot & "WtdMeanAperr" & j
  t3 = Choose(w, "StdUPbRatio", "StdThPbRatio")
  t3 = pscStdShtNot & t3
  ' 206t/238 or 208t/232
  PlaceFormulae "=" & fsCP("A", w) & "/" & t1 & "*" & t3, Rw, m
  PlaceFormulae "=SQRT(" & fsCP("Ae", w) & "^2+(" & t2 & "/2)^2)", Rw, m + 1
Next DpNum
End Sub

The function of the subroutine is paraphrased as follows (remembering that piNumDauPar is always 2 by the time we reach this point: it has been specified by the enclosing If statement (within 'Ludwig Q3' of Squid2.50 Procedural Framework: Part 3):  

    For DpNum = 1 To piNumDauPar
      
      If (pbU = TRUE AND DpNum = 1) OR (pbTh = TRUE AND DpNum = 2)  
        w = 1  
      Else  
        w = 2  
      End If  
      
      If w = 1 --then we are dealing with the 206Pb/238U system
          t1 = StandardData!WtdMeanA1 --calculated by Sub WtdMeanAcalc
          t2 = StandardData!ExtPerr1 --calculated by Sub WtdMeanAcalc
          t3 = StandardData!StdUPbRatio
  t3 = pscStdShtNot & t3
  ' 206t/238 or 208t/232
          PlaceFormulae "=" & fsCP("A", w) & "/" & t1 & "*" & t3, Rw, m
  PlaceFormulae "=SQRT(" & fsCP("Ae", w) & "^2+(" & t2 & "/2)^2)", Rw, m + 1

 
    p = -Std  
    c = piaTh2U8col[p]    
    piSpotOutputCol = piaEqCol[Std, -3]  
  
The code proceeds, apparently without any error-check on the calculated value of MeanV:  
   
    EqnInterp Task.Eqns[-3], -3, MeanV, MeanVferr, 1, 1  
    --Note that Calamari already does this arithmetic, without context  
    --CFs fills the target cell 
    --fsS converts double-precision number to string (not sure why)
    CFs SpotRow, c, fsS(MeanV)  
    
There is, however, an error-check on MeanVferr, as follows:  
    
    If (Std = FALSE OR piaTh2U8ecol[1] > 0) AND  
      (MeanV <> SQUID_Error_Value) AND
      (MeanVferr <> SQUID_Error_Value)

      --CFs fills the target cell 
      --fsS converts double-precision number to string (not sure why)
      CFs SpotRow, c + 1, fsS(100 * MeanVferr)

    End If  
    
    End Sub  