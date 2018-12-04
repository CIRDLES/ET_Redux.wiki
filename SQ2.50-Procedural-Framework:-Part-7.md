Part 6 ends with completion of the preliminary "StandardData" and "SampleData" sheets, and at this point, data-processing can be temporarily (or permanently) halted, and the SQUID-book can be saved and closed for further processing later. (Of course, as an ordinary XLS, it can also be subjected to "offline" manipulation in the meantime.)  
  
Further processing of the SampleData sheet is performed using the green "Group Me" button, which is placed in the top-left corner of the sheet. Pressing the button triggers subroutine "GroupThis", which creates separate sheets of fully-reduced data for different samples. This process essentially involves specifying sample-name prefixes for as many distinct samples as were measured (or grouping all analyses together irrespective of prefix, if desired), tailoring the fional common-Pb correction for the SampleData, and specifying the 'preferred' common-Pb corrected age-type for which an attempt will be made to "group" analyses for each of the separated samples.  
  
Because "Group Me" can be pressed in a previously-saved SQUID-book opened in a newly-initiated instance of Excel, it is necessary for SQUID 2.50 to perform a series of validations: ensuring that the work book contains a sheet named "SampleData", making sure its format and structure is valid, and re-initialising fundamental variables. This documentation attempts to skip over all of that code, extracting only "data-oriented" validation checks potentially applicable to SQUID 3.0 (e.g. the number of analyses on the SampleData sheet, etc.), rather than "platform-oriented" checks stemming from the VBA environment.  

Essentially, the preliminary checks involve (1) finding a worksheet named "SampleData" in the active Excel workbook (else End), and (2) checking that it is formatted correctly. In SQUID 2.50, this involves cycling through all the visible worksheets to find the text "SquidSampleData" in cell E1. When it finds that text, it then searches for the row containing the column-header data (formatted double-underline in the Excel worksheet). In a SampleData sheet unaffected by "offline" modification, the column-headings are in row 6.  
  

***  
## Fundamental Controls  
As illustrated in the Grouping video, primary functionality of the Grouping algorithm in SQUID 2.50 is controlled by three **INDEPENDENT** controls: (1) the Boolean pbGrpAll (portrayed as 2-option radio-button), (2) the Boolean pbExtractAgeGroups (portrayed as check-box), and (3) the integer piOverCtCorrType (portrayed as 3-option radio-button)... **AND SO ON**. These controls are described individually below.  
  
### Boolean pbGrpAll  
This controls whether any attempt will be made to break out SampleData into sample-specific worksheets for subsequent calculations, based on 'sample-prefixes' specified using the first few characters of the spot-names. The existence of meaningful sample-prefixes are by far the most common scenario in real SHRIMP data, so the usual setting for pbGrpAll is FALSE.  
  
It is, however, necessary to account for the pbGrpAll = TRUE case (which is most commonly used when a mount or analytical session analyses only a single unknown, and the 'sample-prefix' is omitted because it is unnecessary). Another important use-case for pbGrpAll = TRUE relates to "legacy" SHRIMP data, in this case meaning pre-2000 SHRIMP data which predated the advent of SQUID-1. At that time, SHRIMP mounts containing multiple samples were not very common, and the concept of 'sample-prefixes' was not widely applied by analysts. (In terms of practical usage by analysts, 'sample-prefixes' were in fact defined and popularised by SQUID itself, rather than having evolved independently.)  
  
### Boolean pbExtractAgeGroups  
This controls whether any attempt will be made to extract a statistically coherent population of analyses of **ONE** specified "Group Date Type" (see list below), per iteration of Group Me. For each sample-prefix (noting that when pbGrpAll = TRUE, the 'sample-prefix' corresponds to the entire contents of the SampleData sheet), the ExtractAgeGroups process finds the **largest** population of spot-analyses for which a weighted mean with a probability-of-fit above a user-specified threshold (usually 0.05) can be calculated. In addition, this largest population must meet a user-specified 'proportion threshold' relative to the total number of analyses with that sample-prefix (usually 0.20).  
  
SQUID 2.50 exerts some control (via 'spinners' on the Group Me form) over the options available to the user for both thresholds. For probability-of-fit, the minimum value is 0.01, followed by 0.05, then increments of 0.05 up to 0.40 (which broadly corresponds to MSWD ~ 1), with the most commonly used value being 0.05 (for "95% confidence"). For population proportion, the minimum value is 0.20 (i.e. 20% of the total number of spots with that sample-prefix), then increments to 1.00, with the most commonly used value being 0.20 (essentially because it encompasses all higher values).  
  
The most usual setting for pbExtractAgeGroups is TRUE, because the extraction of a coherent age for the specified Group Date Type "does no harm" (i.e. an analyst is always free to subsequently modify the Group, or ignore it completely). In addition, in SQUID 2.50, setting pbExtractAgeGroups = TRUE enables spot-specific 'second iteration' common-Pb corrections (as opposed to pbExtractAgeGroups = FALSE, where the initial, 'default' values of sComm64, sComm74, etc. are retained through the entire data-calculation process).  

In SQUID 2.50, the user-specified Group Date Type is applied to all user-defined sample-prefixes (as per the Grouping video). If there is a subset of sample-prefixes for which a second Group Date Type is of interest, it is necessary to conduct a second iteration of the Group Me process. A functional improvement that could be made in Squid3 would be to permit separate specification of the primary Group Date Type of interest for each sample-prefix, at least for display purposes (even if the underlying engine calculates the largest possible Group for **each** possible Group Date Type, for all specified sample-prefixes).  
  
For reference, SQUID 2.50 retains a master-list of Group Date Types, indexed by the integer piGrpDateType as follows:  
  
0 = Total 206Pb/238U Age (by default, this is **not** available to users)  
1 = 204corr 206Pb/238U Age  
2 = 207corr 206Pb/238U Age  
3 = 208corr 206Pb/238U Age  
4 = 204corr 207Pb/206Pb Age  
5 = 204corr 208Pb/232Th Age  
6 = 207corr 208Pb/232Th Age  
7 = 208corr 207Pb/206Pb Age  
  
### Integer (via radio-button) piOverCtCorrType  
This controls whether any attempt will be made to correct SampleData analyses for apparent overcounts (or undercounts) of 204Pb based on analyses of the primary 206Pb/238 (or 208Pb/232Th) reference material (i.e. StandardData). These can arise because count-rates at mass 204 are extremely low, so measurements there are vulnerable to inaccuracy (e.g. if ~0.1 counts/second of the total 204Pb count-rate is contributed by some nuclide that has mass 204 but is not actually 204Pb, significant systematic errors will arise in the 204Pb-based correction for common Pb, which will give inaccurate results). One way to assess the accuracy of 204Pb counts at session-scale is to monitor the (biweight mean) 204Pb-corrected 207Pb/206Pb date measured on the reference material.  
  
The "Perm1 0725" SQUID-book we prepared for the Korea Workshop is an excellent example. IDTIMS data for the GSC reference zircon Z6266 is truly concordant: 206/238 age = 207/206 age = 559 Ma. But if you scroll to the right on the StandardData sheet and look at the base of the spot-rows, you’ll see that the biweight mean 204Pb-corrected 207Pb/206Pb date measured for the session is 544 +/- 9 Ma (95% confidence). This is not within error of the IDTIMS reference value, so there is a problem, which can often be traced to the accuracy of the 204Pb-correction. The fact that the measured mean is 'young' relative to the reference value suggests that 204Pb has been "overcounted" (i.e. 'too much' signal has been measured at mass 204, and some of it is not 204Pb). The spot-specific magnitude of this "overcount" is defined by ["204 overcts/sec (fr. 207)"] column on the StandardData sheet, with the biweight mean for the session coming out at 0.083 +/- 0.06 counts/second (95% confidence).

Careful analysts will be concerned about the effect of these "extra" counts at mass 204Pb on the "204Pb-corrected" data obtained from their unknown samples. One way to correct for this effect is to simply subtract 0.083 +/- 0.06 counts/second from the measured counts/second at mass 204 for **each and every unknown analysis**. The "Force concordance of 207Pb/235U - 206Pb/238U ages" radio-button enforces this subtraction for every analysis across all Grouped-samples. Similarly, the "Force concordance of 208Pb/232Th - 206Pb/238U ages" radio-button enforces an analogous subtraction for every analysis across all Grouped-samples, but based rather on 204Pb-corrected 208Pb/232Th, rather than 204Pb-corrected 207Pb/206Pb.
  
In arithmetical terms, the 204Pb-overcount correction **potentially** involves replacing the originally calculated ["204/206"] for **all** analyses on the SampleData sheet (i.e. across all sample-prefixes). In SQUID 2.50, the user must specify one of three options:

* piOverCtCorrType = 0: "No overcount correction - use measured 204Pb" indicates that ["204/206"] as originally calculated for the SampleData sheet should be retained through all subsequent calculations. This is also the default.    
  
* piOverCtCorrType = 1: "Force concordance of 207Pb/235U - 206Pb/238U ages" indicates that the originally calculated ["204/206"] should be recalculated spot-by-spot for **all** sample-prefixes (i.e. every row in SampleData). This recalculation uses the original ["204Cps"], ["BackgroundCps"] and ["206Cps"] values, and institutes the subtraction of the biweight mean ["204 overcts/sec (fr. 207)"] value from **each and every** spot-value. The associated spot-specific ["204/206 %err"] value is also recalculated via quadratic addition of the biweight 95% confidence interval of ["204 overcts/sec (fr. 207)"] to the other sources of uncertainty. The arithmetic is detailed below.  
     
* piOverCtCorrType = 2: "Force concordance of 208Pb/232Th - 206Pb/238U ages" indicates that the originally calculated ["204/206"] should be recalculated spot-by-spot for **all** sample-prefixes (i.e. every row in SampleData). This recalculation uses the original ["204Cps"], ["BackgroundCps"] and ["206Cps"] values, and institutes the subtraction of the biweight mean ["204 overcts/sec (fr. 208)"] value from **each and every** spot-value. The associated spot-specific ["204/206 %err"] value is also recalculated via quadratic addition of the biweight 95% confidence interval of ["204 overcts/sec (fr. 208)"] to the other sources of uncertainty. The arithmetic is detailed below.  
  
***  
  
## Procedure  
The first arithmetic in the code appears to relate to the third of the three controls described above. In SQUID 2.50, the calculations are carried out on a worksheet-by-worksheet basis, after SampleData has already been broken out into its sample-prefix sheets (if pbGrpAll = TRUE). So the below code is repeated for each sheet.
  
    Frw = plaFirstDatRw(0) --"first data-row" (after column-header row)
    Lrw = plaLastDatRw(0) --"last data-row"
  
    If (pbExtractAgeGroups = TRUE) AND (piOverCtCorrType > 0)  
    --The dual condition here is curious: I see no a priori reason why pbExtractAgeGroups
    --must be TRUE (although it is undoubtedly how SQUID 2.50 operates here). Ludwig's 
    --verbatim comment for the overcount-correction equation is:
    --OverctCorr 4/6 = (204cpsTot)-BkrdCps-OverctCPS)/(206cpsTot-BkrdCps)
    --Note that the brackets are mismatched, and the meaning of "cpsTot" is not completely
    --clear. Possibly/probably "total counts at mass", without background subtraction.
    
      For m = Frw To Lrw
        GetSpotGroupingInfo Cells(m, 1)
        --This subroutine updates the references to 204cps, BackgroundCps, 206cps, Nscans
        --and the corresponding count_time_sec values, and will not be documented. Partly
        --because it contains a bug that invalidates the calculation of the spot-by-spot
        --uncertainty associated with the 204-overcount correction, but only when the 
        --original machine-data file was XML (PD files are not affected).
        
        FinalTerm = "=1E-32"
        
        If piOverCtCorrType = 1 --select appropriate BIWEIGHT MEAN value
          
          FinalTerm = "= ( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
            StandardData!Pb204OverCts7corr ) / 
            ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )"
          
        ElseIf piOverCtCorrType = 2
          
          FinalTerm = "=( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
            StandardData!Pb204OverCts8corr ) / 
            ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )"
          
        End If
        
        PlaceFormulae FinalTerm, m, Pb46col --overwrites "raw" ["204/206"] with new formula
        --As mentioned above, Squid3 should "archive" the original ["204/206"] under a 
        --different name (e.g. ["Raw 204/206"]), prior to this overwrite.
        
        --Now calculate the uncertainty associated with overcount-corrected ["204/206"] 
        If piNscans > 0 --trivial; I don't think the code can run this far otherwise
          
          --Ludwig labels Term1 as "var tot204cts":
          Term1 = ["total 204 cts/sec"] / ( piNscans * count_time_sec[204] )

          --Ludwig labels Term2 as "var xs 204cps". Note also that SQUID 2.50 contains a 
          --bug here: Ludwig hard-coded the value StandardData!Pb204OverCts7corrEr, but 
          --of course, the value used should depend on piOverCtCorrType. The following
          --If clause is my own insertion, to address the bug.
          
          If piOverCtCorrType = 1 --select appropriate BIWEIGHT c95% UNCERTAINTY
            Term2 = (StandardData!Pb204OverCts7corrEr)^2
          ElseIf piOverCtCorrType = 2
            Term2 = (StandardData!Pb204OverCts8corrEr)^2
          End If
          
          --Ludwig labels Term3 as "var bkrdcps". Note that the below reference to
          --["204/206"] targets the overcount-corrected value, not the "raw" value.
          Term3 = ( 1 - ["204/206"] )^2 * ["Bkrd cts/sec"] / 
                      ( piNscans * count_time_sec[Bkrd] )
          
          --Ludwig does not label Term4, which approximates Net206cps:
          Term4 = ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )
          
          --Finally, Term5 defines the expression for percentage uncertainty. Again, the
          --reference to ["204/206"] targets the overcount-corrected (not "raw") value.
          Term5 = 100 * SQRT( Term1 + Term2 + Term3 ) / Term4 / ABS( ["204/206"] )  
  
I have a couple of problems here. Firstly, Term1 and Term3 are dimensionally inconsistent with Term2. Term1 and Term3 both have units of "cps/s", whereas Term2 has units of "cps^2". So there is clearly an issue with adding the three quantities together. Secondly, Term5 as a whole should be dimensionless, irrespective of whether it is expressed in percentage or absolute terms, because the associated value (["204/206"]) is dimensionless. So given that Term4 obviously has units "cps", it is clear that SQRT( Term1 + Term2 + Term3 ) should also have units "cps". It is clear that Term2 has the "correct" units for this to happen, but Term1 and Term3 do not.  
  
This is a difficult one to tackle because I am not aware of any other documentation (by anyone) that covers error propagation associated with the overcount correction. But I think there are two separate issues here:  
  
1. The occurrence of the term "( piNscans * count_time_sec[i] )", with units "s", in the denominators of both Term1 and Term3. The only reason I can think of for including the total (analysis-wide) integration-time at the 204 and background peaks would be if the numerator of Term1 and Term3 originally comprised a simple sum of ALL the counts recorded (across ALL the scans) at mass-stations 204 and background, respectively. In that scenario, the numerator of Term1 and Term3 would have had units "counts", so when divided the denominator term, Term1 and Term3 as a whole would then have units "cps". I think it is possible that Ludwig modified the units of the data from which the numerators of Term1 and Term3 are derived, and either forgot or didn't realise that once the numerator had units "cps", the denominator term is no longer needed.  

2. 
        Set Ce = Range(fsAddr(m, 1 + piPb46col))
        Ce.Formula = "=" & fsFcell(term5, m)
        
        If IsNumeric(Ce) Then
          temp = fvMax(0.000000001, fvMin(Ce, 9999))
        End If
        
        Ce.NumberFormat = "0"
      End If
      
    Next m
    
    Application.Calculate
    
    With Cells(Frw - 1, piPb46col)
      .Formula = fsVertToLF("overct|corr.|") & .Text
      Note .Row, .Column, "Corrected for excess 204 counts inferred from average 20" _
         & fsS(6 + piOverCtCorrType) & "-corrected Standard spots"
    End With
  End If
  
