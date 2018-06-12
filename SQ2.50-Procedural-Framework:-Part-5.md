The final phase of Loop A "cleans up" the 232Th/238U calculations in the Perm2 and Perm4 cases (i.e. where piNumDauPar = 2): the subroutine ThUfromA1A2 can now be executed properly, because WtdMeanA1 and WtdMeanA2 now both exist. Unfortunately, this entails some really nasty code, much of which looks (to my eye) obsolete and pointless. But I can't be certain, so I have documented it below.  

Recalling that pbHasTh is TRUE if the run-table contains at least one peak with mass 232, 248 or 264 (which it usually does, for geochronology), and pbHasU is TRUE if the run-table contains at least one peak with mass 238, 254 or 270 (which it almost always will, for geochronology), then the code for the Perm2 and Perm4 scenarios proceeds (from the end of Part 4) as follows:
  
      If (pbHasTh = TRUE) AND (pbHasU = TRUE) AND (piNumDauPar = 2)
  
        --Then replace the dummy values of "1" for 232Th/238U with true formulae
        If (pbStd = TRUE) AND (piNumDauPar = 2)
      
        Set CalibConst1 = frSr(1 + plaFirstDatRw[1], [WtdMeanA1].Column, Lrw)  
  
The previous line looks like it contains a bug: this frSr statement defines a one-column cell-range containing the calibration-constant values for the **primary** calibration constant (i.e. 206Pb/238U for Perm2, 208Pb/232Th for Perm4), but the use of "1 + plaFirstDatRw[1]" means that the cell-range **excludes** the first row! Having stepped through the code, I am convinced this is a slip, and that the "1 +" should be deleted. Let's leave it in place for now, because with respect to our SQUID-books of record, it's "what SQUID 2.50 does".  
  
The next line of code invokes a SQUID 2.50 subroutine which Ludwig named "Clean", which is a bit confusing, because Microsoft VBA has a function of the same name, which does a different thing. For the sake of this documentation (and to allay my own considerable confusion!), I have renamed Ludwig's subroutine "SQUIDClean". In addition to the first two arguments (which are the input and output cell-ranges) and the third argument (which enumerates the "clean" data-rows), SQUIDClean has 7 optional Boolean arguments, the first 6 of which are assigned their default values. The last ("AddStrikeThru") is set to TRUE, where its default is FALSE:  

        SQUIDClean CalibConst1, CleanedConst, 0, , , , , , , TRUE  
        --subroutine documented separately  
  
In this context, SQUIDClean takes the input range of 20 (not 21!) **primary** calibration-constant values (remember that the first row is ignored owing to the bug described above), and "cleans" them to remove those that have already been excluded via the application of Strikethrough font as part of the WtdMeanAcalc subroutine earlier. CleanedConst comprises the 15 **primary** calibration-constant values that survive the cleaning process.   
      
        AvCalibrConst = Average( CalibConst1 )  
      
        If CleanedConst.Count < CalibConst1.Count --these "counts" refer to number of rows
          p = 12  
        Else
          p = 0
        End If
  
I do not understand the relevance of the parameter p. As far as I can see, its sole purpose is to force multiple iterations of the subroutine ThUfromA1A2 in the code below, but the benefit of these iterations remains unclear, as I can't see any place that the value of p or its dependents actually influences the input to ThUfromA1A2... The code continues:
    
        Do
          
          p = p + 1
          AvCalibrConst0 = AvCalibrConst
      
          For DatRow = Frw To Lrw
            ThUfromA1A2 pbStd, (DatRow), FALSE
            --because WtdMeanA1 and WtdMeanA2 now exist
            --subroutine previously documented (Procedure Part 3)
          Next DatRow
      
          Recalculate
          
          If (p > 12) OR ( (pbStd = TRUE) AND (piNumDauPar = 2) ) = FALSE  
            Exit Do
          End If  
          
          AvCalibrConst = Average( CalibConst1 )
          vTmp = 100 * Abs( (AvCalibrConst - AvCalibrConst0) / AvCalibrConst )  
          
        Loop Until (p > 1) AND (vTmp < 0.001)
    
        If (piaPpmUcol[-pbStd] > 0) AND (piaPpmThcol[-pbStd] > 0) 
        --i.e. if the StandardData (or SampleData) sheets has columns 
        --for BOTH "ppmU" and 'ppmTh":
        
          sTmp = fsS(-pbStd)
          Term1 = " = ["232Th/238U"] * ["ppmU"] * 0.9678 "
      ValCol = fiColNum("ppmth(" & sTmp & ")")
    
      If ValCol > 0 Then
        PlaceFormulae Term1, Frw, ValCol, Lrw
        Nformat piaPpmThcol(1), , True
      End If
      
    End If
    
    If pbStd Then
      FindStr pscRejectedSpotNums, r, c, 3 + plaLastDatRw(1), , 10 + plaLastDatRw(1)
      
      If r > 0 And c > 0 Then
        Fonts r + 1, c, , , vbRed, True, xlRight, 12, , , pscFluff, , "arial narrow"
      End If
      
    End If
    
  End If
  
Loop Until Not pbStd Or pbStdsOnly  ' Loop A (end of Std-Sample Loop

