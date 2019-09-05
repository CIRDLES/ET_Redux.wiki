After completing the "Part 7b" block on each Grouped-sample sheet, Ludwig plunges straight into the process of extracting coherent populations (based on the user-specified Group Date Type), via an automated process. 

**A note on confusing terminology:** Ludwig was in the habit of referring to analyses subdivided and 'grouped' on the basis of a common spot-prefix (i.e. the basis for the tree structure in Squid3) as 'grouped-samples', and I have largely followed that usage. These 'grouped-samples' (i.e. shared-prefix analyses) should **not** be conflated with the 'Group' part of the upcoming 'Extract Group' subroutine, and its components. Within each grouped-sample, 'Extract Group' refers to the identification of (the largest possible) **subset** population of analyses (and uncertainties) for which Group Date Type values are sufficiently similar that calculating a WtdAv for the subset population yields A probability of equivalence higher than the user-specified threshold value. So essentially, "Extract Group" is an automated "P-hacking" process undertaken **within** each 'grouped-sample' dataset.

Recall that for reference, SQUID 2.50 retains a master-list of Group Date Types, indexed by the integer piGrpDateType as follows:

0 = Total 206Pb/238U Age (by default, this is not available to users)  
1 = 204corr 206Pb/238U Age  
2 = 207corr 206Pb/238U Age  
3 = 208corr 206Pb/238U Age  
4 = 204corr 207Pb/206Pb Age  
5 = 204corr 208Pb/232Th Age  
6 = 207corr 208Pb/232Th Age  
7 = 208corr 207Pb/206Pb Age  

Ludwig's code starts with a simple test to make sure the population of analyses for the grouped-sample is large enough for ExtractGroup to bother with:

    plHdrRw = flHeaderRow --picks up index-number of column header-row.
    --Note that Lrw is the index-number of the last row of data.

    If (Lrw - plHdrRw) <= 3
      TooFew = TRUE --no attempt to ExtractGroup when n (population) < 4
    Else
      TooFew = FALSE
    End If

    If (TooFew = FALSE) AND (pbExtractAgeGroups = TRUE)
    
      Set ar2 = frSr(Frw, GrpAgetypeCol, Lrw, 1 + GrpAgetypeCol)
      --This defines ar2 as a 2-column array comprising the user-specified Group Date Type,
      --its uncertainty (1sigma absolute), from first row to last **WITHIN** the 
      --'grouped-sample' population under consideration
      
      ExtractGroup False, pdMinProb, ar2, AgeResult:=AgeVal, TypeCol:=GrpAgetypeCol
      --Subroutine ExtractGroup to be documented separately
      
    End If --(TooFew = FALSE) AND (pbExtractAgeGroups = TRUE)
  
**2019-09-05** We have come back out of ExtractGroup, into top-level GroupThis. The next and possibly last segment of code is the following (Copy-Pasted direct from SQUID 2.50):
  
    If piPb46col > 0 And piPb76col > 0 And piPb6U8_totCol > 0 Then
      FindStr "238/206*", , Col, plHdrRw
    
      If Col > 0 Then
    
        If AgeVal = 0 Or AgeVal > 300 Then
          ReDim inpdat(1 To 1, 1 To 5)    ' If not DIMmed then sqConcAge crashes
          sqConcAge True      '  because the WtdXYmean call becomes illegal.
        End If