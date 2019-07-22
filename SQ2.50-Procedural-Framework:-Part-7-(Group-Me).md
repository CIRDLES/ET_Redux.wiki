Part 6 ends with completion of the preliminary "StandardData" and "SampleData" sheets, and at this point, data-processing can be temporarily (or permanently) halted, and the SQUID-book can be saved and closed for further processing later. (Of course, as an ordinary XLS, it can also be subjected to "offline" manipulation in the meantime.)  
  
Further processing of the SampleData sheet is performed using the green "Group Me" button, which is placed in the top-left corner of the sheet. Pressing the button triggers subroutine "GroupThis", which creates separate sheets of fully-reduced data for different samples. This process essentially involves specifying sample-name prefixes for as many distinct samples as were measured (or grouping all analyses together irrespective of prefix, if desired), tailoring the fional common-Pb correction for the SampleData, and specifying the 'preferred' common-Pb corrected age-type for which an attempt will be made to "group" analyses for each of the separated samples.  
  
Because "Group Me" can be pressed in a previously-saved SQUID-book opened in a newly-initiated instance of Excel, it is necessary for SQUID 2.50 to perform a series of validations: ensuring that the work book contains a sheet named "SampleData", making sure its format and structure is valid, and re-initialising fundamental variables. This documentation attempts to skip over all of that code, extracting only "data-oriented" validation checks potentially applicable to Squid3 (e.g. the number of analyses on the SampleData sheet, etc.), rather than "platform-oriented" checks stemming from the VBA environment.  

Essentially, the preliminary checks involve (1) finding a worksheet named "SampleData" in the active Excel workbook (else End), and (2) checking that it is formatted correctly. In SQUID 2.50, this involves cycling through all the visible worksheets to find the text "SquidSampleData" in cell E1. When it finds that text, it then searches for the row containing the column-header data (formatted double-underline in the Excel worksheet). In a SampleData sheet unaffected by "offline" modification, the column-headings are in row 6.  
  

***  
## Fundamental Controls  
As illustrated in the Grouping video, primary functionality of the Grouping algorithm in SQUID 2.50 is controlled by four **INDEPENDENT** controls: 

1. Boolean pbGrpAll (portrayed as 2-option radio-button)
2. Boolean pbExtractAgeGroups (portrayed as check-box)
3. Boolean pbGrpCommPbSpecific (portrayed as check-box)
4. Integer piOverCtCorrType (portrayed as 3-option radio-button)  
  
These controls are described individually below.  
  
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
  
### Boolean pbGrpCommPbSpecific  
In SQUID 2.50, this controls the nature of the common-Pb correction applied to **the set of** Grouped-samples. When pbGrpCommPbSpecific = TRUE, every analysis across all of the Grouped-sample sheets is corrected using a **single, constant set** of common-Pb isotopic compositions (206Pb/204Pb, 207Pb/206Pb and 208Pb/206Pb) explicitly specified by the user. In the absence of suitable input, SQUID 2.50 defaults these values to present-day (0 Ma) values derived from the Stacey & Kramers (1975) model. 
  
When pbGrpCommPbSpecific = FALSE (and In SQUID 2.50, this option is only available when pbExtractAgeGroups = TRUE, for reasons that are not clear), every analysis across all of the Grouped-sample sheets determines **its own, spot-specific common-Pb composition** in order to perform the common-Pb correction, based on the 'preliminary' age of the analysis (as determined using sComm64, sComm76 and sComm86 during initial calculation of the SampleData sheet) and the Stacey & Kramers (1975) model. In practice, this involves a spot-specific, iterative calculation that ultimately matches the Stacey-Kramers age used to derive the relevant common-Pb compositions, with the common-Pb corrected age of that sample spot.

In general, most geological applications are best served by pbGrpCommPbSpecific = FALSE, because even in scenarios dominated by analyses of similar-aged/cogenetic samples, the overall behaviour of pbGrpCommPbSpecific = FALSE converges towards that established by pbGrpCommPbSpecific = TRUE, while continuing to flexibly accommodate isolated departures from the assumption of a cogenetic suite of analyses.  
  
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
The first arithmetic in the code appears to relate to the third of the three controls described above. In SQUID 2.50, the calculations are carried out on a worksheet-by-worksheet basis, after SampleData has already been broken out into its sample-prefix sheets (if pbGrpAll = TRUE). **So the below code is repeated for each sheet.**
  
    Frw = plaFirstDatRw(0) --"first data-row" (after column-header row)
    Lrw = plaLastDatRw(0) --"last data-row"
  
    If (pbExtractAgeGroups = TRUE) AND (piOverCtCorrType > 0)  
    --The dual condition here is curious: I see no a priori reason why pbExtractAgeGroups
    --must be TRUE (although it is undoubtedly how SQUID 2.50 operates here). I think we
    --should experiment with retaining only the second part of the If clause.  
    --Ludwig's verbatim comment for the overcount-correction equation is:
    --OverctCorr 4/6 = (204cpsTot)-BkrdCps-OverctCPS)/(206cpsTot-BkrdCps)
    --The parentheses are mismatched (first closing one should be deleted).  
    --"cpsTot" refers to "total counts at mass", without background subtraction.
    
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
        
The next step is to calculate the uncertainty associated with overcount-corrected ["204/206"], but I believe Ludwig's arithmetic contains mathematical errors. I have sought to prove this, formulate an alternative, and demonstrate its correctness, at https://github.com/CIRDLES/Squid/issues/348. That page covers the issues in detail. The below code compiles both of the candidate expressions: terms defined by Ludwig's SQUID 2.50 math are suffixed 'KL'; my proposed revisions lack that suffix. The unclosed For loop continues:
   
        If piNscans > 0 --trivial; I don't think the code can run this far otherwise
          
          --Ludwig labels Term1KL as "var tot204cts":
          Term1KL = ["total 204 cts/sec"] / ( piNscans * count_time_sec[204] )
          
          --Reformulated correctly:
          Term1 = ( ABS( ["total 204 cts/sec"] - ["Bkrd cts/sec"] ) / 
                    ( piNscans * count_time_sec[204] ) )

          --Ludwig labels Term2KL as "var xs 204cps":
          Term2KL = (StandardData!Pb204OverCts7corrEr)^2
          --But hard-coding the value StandardData!Pb204OverCts7corrEr is incorrect: 
          --of course, the value used should depend on piOverCtCorrType. The following
          --If clause is my own insertion, to address the bug.
          
          If piOverCtCorrType = 1 --OverCts7corrEr

            Term2 = (StandardData!Pb204OverCts7corrEr)^2
  
          ElseIf piOverCtCorrType = 2 --OverCts8corrEr

            Term2 = (StandardData!Pb204OverCts8corrEr)^2

          End If
          
          --Ludwig labels Term3KL as "var bkrdcps". Note that the below reference to
          --["204/206"] targets the overcount-corrected value, not the "raw" value.
          Term3KL = ( 1 - ["204/206"] )^2 * ["Bkrd cts/sec"] / 
                      ( piNscans * count_time_sec[Bkrd] )
          
          --Reformulated correctly, Term3 depends on the value of piOverCtCorrType:
          If piOverCtCorrType = 1 --OverCts7corr
          
            Term3 = ( ( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
                      StandardData!Pb204OverCts7corr )^2 / 
                      ( piNscans * count_time_sec[206] * 
                      ABS( ["total 206 cts/sec"] - ["Bkrd cts/sec"] ) )
          
          ElseIf piOverCtCorrType = 2 --OverCts8corr
          
            Term3 = ( ( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
                      StandardData!Pb204OverCts8corr )^2 / 
                      ( piNscans * count_time_sec[206] * 
                      ABS( ["total 206 cts/sec"] - ["Bkrd cts/sec"] ) )
          
          End If

          --Ludwig does not label his Term4KL, which approximates Net206cps:
          Term4KL = ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )

          --Reformulated correctly, Term4 depends on the value of piOverCtCorrType:
          If piOverCtCorrType = 1 --OverCts7corr
          
            Term4 = ( ABS( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
                      StandardData!Pb204OverCts7corr ) )
          
          ElseIf piOverCtCorrType = 2 --OverCts8corr
          
            Term4 = ( ABS( ["total 204 cts/sec"] - ["Bkrd cts/sec"] - 
                      StandardData!Pb204OverCts8corr ) )
          
          End If
        
          --Ludwig's Term5KL defines the expression for percentage uncertainty. Again, 
          --his reference to ["204/206"] targets the overcount-corrected (not "raw") 
          --value.
          Term5KL = 100 * SQRT( Term1KL + Term2KL + Term3KL ) / Term4KL / 
                      ABS( ["204/206"] )  
  
          --The reformulated version of Term5 makes no reference to the associated value;
          --this is because the reformulated Terms1-4 are now fractional:
          Term5 = 100 * SQRT( Term1 + Term2 + Term3 ) / Term4
                 
          Set Ce = Range(fsAddr(m, 1 + piPb46col)) --selects cell to the right of overcount-
          --corrected ["204/206"], in order to place its %err value. As mentioned above, 
          --Squid3 should "archive" the original ["204/206 %err"] under a different name (e.g.
          --["Raw 204/206 %err"]), prior to this overwrite.

          --Finally, place the chosen expression for overcount-corrected ["204/206 %err"]:
          --Ce.Formula = "=" & fsFcell(Term5KL, m) --LUDWIG expression, commented out
          Ce.Formula = "=" & fsFcell(Term5, m) --REVISED expression, used in Squid3
         
          --The next If tries to impose a range of 1e-9 < %err < 9999, but the variable 
          --"temp" appears unused in this context, so I am not sure it serves any purpose.
          If IsNumeric(Ce) 
            temp = fvMax(0.000000001, fvMin(Ce, 9999))
          End If
        
        End If --piNscans > 0
        
      Next m
      
      Application.Calculate --refreshes all the arithmetic, now that the original ["204/206"]
      --and its %err have been supplanted by their overcount-corrected analogues
      
      --Finally, Ludwig amends the heading of the ["204/206"] column  by adding the prefix
      --"overct corr.", but I do NOT recommend this for Squid3. Note also that SQUID 2.50
      --does not retain the measured ["204/206"] and its %err; the expressions for the 
      --overcount-corrected value and %err are written straight over the top. I really don't
      --like that; as outlined above, I would much prefer instead that the "raw/measured"
      --["204/206"] and its %err were archived unused to facilitate pre/post-correction
      --comparisons, and that the overcount-corrected value and %err assume the "true" place
      --of ["204/206"] and its %err in all the relevant arithmetic.

      --But Ludwig does add a "hover-note" to the header, which I do like. It can be 
      --para-phrased as:
      
      With Cells(Frw - 1, piPb46col)

        If piOverCtCorrType = 1 --OverCts7corr

          Note .Row, .Column, "Corrected for excess 204 counts inferred
             from average 207Pb-corrected Standard spots"
  
        ElseIf piOverCtCorrType = 2 --OverCts8corr

          Note .Row, .Column, "Corrected for excess 204 counts inferred
             from average 208Pb-corrected Standard spots"

        End If

      End With

    End If --(pbExtractAgeGroups = TRUE) AND (piOverCtCorrType > 0), although see opening 
    --of If clause for the probable irrelevance of (pbExtractAgeGroups = TRUE)
  
As far as I can tell, this concludes the row-by-row implementation of the 204-overcount correction of ["204/206"] (when invoked) on Grouped-sample sheets. This first section of the procedure also introduces the concept of 'column-swapping' at isotopic-ration-column level, whereby a measured ["NUM/DEN"] and its %err can be substituted by user-defined arithmetical expression. This is relevant because SQUIID 2.50 permits **user-defined** column-swapping as a Task Editor (i.e. Expression Manager in Squid3) feature. So the operation of "overcount-correcting" the ratio ["204/206"] can be considered an application of this feature that is sufficiently 'mainstream' that the U-Th-Pb data-reduction routine handles it (when invoked) as a matter of course. The extent to which Squid3 should support broader functionality (i.e. on any 'ratio of interest', according to user-defined arithmetic) remains an open question.  
  
Ludwig follows this block with some old code that Sorts the rows, and places some of the WtdMeanA parameters directly on each Grouped-sample sheet. I doubt that any of it is relevant to Squid3; so the next step is to commence the process of calculating (or applying specified) common Pb ratios to the Grouped-sample-specific radiogenic isotopic ratios. 

Recall that for reference, SQUID 2.50 retains a master-list of Group Date Types, indexed by the integer piGrpDateType as follows:  
  
0 = Total 206Pb/238U Age (by default, this is **not** available to users)  
1 = 204corr 206Pb/238U Age  
2 = 207corr 206Pb/238U Age  
3 = 208corr 206Pb/238U Age  
4 = 204corr 207Pb/206Pb Age  
5 = 204corr 208Pb/232Th Age  
6 = 207corr 208Pb/232Th Age  
7 = 208corr 207Pb/206Pb Age
 
Ludwig's code for spot-specific common Pb corrections is muddied by poor logic. In essence, it can be written as:
  
    If (pbExtractAgeGroups = TRUE)
      If (pbGrpCommPbSpecific = FALSE)
        --Option 1: Apply SPOT-SPECIFIC common-Pb ratios based on spot ages as dictated by 
        --piGrpDateType, in conjunction with Stacey & Kramers (1975) common Pb evolution model 
      Else
        --Option 2: Apply ONE CONSTANT SET of common-Pb ratios (manually defined by user) to   
        --every spot, with NO reference to piGrpDateType or Stacey & Kramers (1975) model 
      End If --(pbGrpCommPbSpecific = FALSE)
    Else
      --Option 3: Retain THE CONSTANT DEFAULT SET of common-Pb ratios (i.e. sComm64, sComm76,  
      --etc) for every spot, with NO reference to piGrpDateType or Stacey & Kramers (1975)
    End If --(pbExtractAgeGroups = TRUE)

Basically, there are very few real-life scenarios where Option 3 is best. So in Ludwig's model, if the user wants to customise the common Pb compositions (used in the common Pb correction) in ANY way, either for all the Grouped-samples as a whole (Option 2), or for each spot individually (Option 1), then the user must set pbExtractAgeGroups = TRUE. But the thing is, customising the common Pb compositions, and extracting a statistically coherent age-population based on a chosen piGrpDateType, are two quite different processes, and those processes are not necessarily strongly associated in an isotopic/geological sense.

For example, in a sample comprising analyses of detrital zircons with profound age heterogeneity, Option 1 is by far the (geologically) best way to select common Pb compositions for enacting the correction, because Option 1 caters for the fact that age varies widely from grain to grain, therefore contemporaneous bulk-Earth common Pb (as modelled by Stacey & Kramers, 1975) displays similar grain-to-grain variation. However, Ludwig's model requires pbExtractAgeGroups = TRUE before users can access Option 1, and that doesn't necessarily make much sense, because determining the largest statistically-coherent population is of limited relevance in studies of detrital zircons. This is because for provenance spectra, the traditional null hypothesis (all analyses are equal, with dispersion explained by analytical uncertainty) is known a priori to be false. 

(In contrast, Ludwig's structure works well for samples dominated by analyses of cogenetic magmatic grains, where pbExtractAgeGroups = TRUE is useful and relevant, as are Option 1 and Option 2 for the common Pb correction.)

Essentially, I contend that the Booleans pbExtractAgeGroups and pbGrpCommPbSpecific are best modelled as independent. Furthermore, I suggest that Option 3 is simply a special case of Option 2, and could be framed as the 'default' case of Option 2 (albeit with values editable by users interested in genuine choice. So in terms of a 'truth-table':

**(pbExtractAgeGroups = TRUE) AND (pbGrpCommPbSpecific = FALSE)**
- Geologically often relevant (magmatics)
- Very common user-mode
- Well handled by Ludwig
- Squid3 to implement unchanged

**(pbExtractAgeGroups = TRUE) AND (pbGrpCommPbSpecific = TRUE)**
- Geologically sometimes relevant (well-characterised magmatics)
- Uncommon user-mode (not as flexible as above)
- Well handled by Ludwig [although Option 2 default values are Stacey-Kramers common Pb at 0 Ma, not super-helpful].
- Squid3 to implement mostly unchanged [although Option 2 default values would be Option 3 values, should be better].

**(pbExtractAgeGroups = FALSE) AND (pbGrpCommPbSpecific = FALSE)**
- Geologically often relevant (detritals)
- WOULD BE common user-mode
- NOT handled by Ludwig AT ALL
- Squid3 would allow it!

**(pbExtractAgeGroups = FALSE) AND (pbGrpCommPbSpecific = TRUE)**
- Geologically rarely relevant (detritals in which surface Pb is much more prevalent than initial Pb?)
- Uncommon user-mode
- INDIRECTLY handled by Ludwig [via Option 3 only, not editable].
- Squid3 to implement full Option 2 functionality [albeit with 'default' values derived from Option 3].

In the code, the waters are muddied by poor logic, but I will document it as it is written, with my suggestions as annotations:

    If (pbExtractAgeGroups = TRUE) --I believe this clause is spurious; the following code
    --ought to be enacted irrespective of the value of this Boolean. so my code-indenting
    --for the remainder of this "If clause" does not honour the existence of this first line

    If (piPb46col = 0) AND (piPb76col = 0) AND (piPb86col = 0) --i.e. if none of ["204/206"],
    --["207/206"], ["208/206"] exist! Should always be FALSE, as these ratios are all mandated 
    --whenever their constituent mass-stations are present.
    
      piGrpDateType = 0
      
    End If
    
    --SQUID 2.50 places the ~4 new (currently non-existent) columns related to row-by-row 
    --common-Pb corrections immediately to the left of the first appearing age-type in its 
    --SampleData column-headers. I have skipped that code, and moved on to some remodelled
    --logic governing the existence of the new columns (there will be up to 4 of them):
    
    If (piGrpDateType > 0) --i.e. for any user-defined choice of Group Date Type

      --Leftmost most is the Stacey-Kramers age of the common Pb, which is only applicable
      --when using Stacey-Kramers ratios to perform the correction: 
      
      If (pbGrpCommPbSpecific = FALSE) --i.e. common Pb defined by Stacey-Kramers:
      
        --Create a NEW column with column-index SKageCol, and name ["Age S-K ComPb"]
        --Note there is no dependence on the existence of any particular ratio(s).
        
      End If
      
      --Second from left is the SPOT-SPECIFIC 206/204 of the common Pb.
      --This is essentially a row-by-row replacement of the previous 'global' sComm64.
      --It is defined whenever ["204/206"] exists for the Sample (which is nearly always).
       
      If (piPb46col > 0) --i.e. if ["204/206"] exists
      
        --Create a NEW column with column-index piSK64col, and name ["ComPb 206/204"]
        --Note there is no dependence on the value of Boolean pbGrpCommPbSpecific.
        
      End If
      
      --Third from left is the SPOT-SPECIFIC 207/206 of the common Pb.
      --This is essentially a row-by-row replacement of the previous 'global' sComm76.
      --It is defined whenever ["207/206"] exists for the Sample (which is ?always).
       
      If (piPb76col > 0) --i.e. if ["207/206"] exists
      
        --Create a NEW column with column-index piSK76col, and name ["ComPb 207/206"]
        --Note there is no dependence on the value of Boolean pbGrpCommPbSpecific.
        
      End If      
      
      --Fourth from left is the SPOT-SPECIFIC 208/206 of the common Pb.
      --This is essentially a row-by-row replacement of the previous 'global' sComm86.
      --It is defined whenever ["208/206"] exists for the Sample (which is ?always).
       
      If (piPb86col > 0) --i.e. if ["208/206"] exists
      
        --Create a NEW column with column-index piSK86col, and name ["ComPb 208/206"]
        --Note there is no dependence on the value of Boolean pbGrpCommPbSpecific.
        
      End If            
