Part 6 ends with completion of the preliminary "StandardData" and "SampleData" sheets, and at this point, data-processing can be temporarily (or permanently) halted, and the SQUID-book can be saved and closed for further processing later. (Of course, as an ordinary XLS, it can also be subjected to "offline" manipulation in the meantime.)  
  
Further processing of the SampleData sheet is performed using the green "Group Me" button, which is placed in the top-left corner of the sheet. Pressing the button triggers subroutine "GroupThis", which creates separate sheets of fully-reduced data for different samples. This process essentially involves specifying sample-name prefixes for as many distinct samples as were measured (or grouping all analyses together irrespective of prefix, if desired), tailoring the fional common-Pb correction for the SampleData, and specifying the 'preferred' common-Pb corrected age-type for which an attempt will be made to "group" analyses for each of the separated samples.  
  
Because "Group Me" can be pressed in a previously-saved SQUID-book opened in a newly-initiated instance of Excel, it is necessary for SQUID 2.50 to perform a series of validations: ensuring that the work book contains a sheet named "SampleData", making sure its format and structure is valid, and re-initialising fundamental variables. This documentation attempts to skip over all of that code, extracting only "data-oriented" validation checks potentially applicable to SQUID 3.0 (e.g. the number of analyses on the SampleData sheet, etc.), rather than "platform-oriented" checks stemming from the VBA environment.  

Essentially, the preliminary checks involve (1) finding a worksheet named "SampleData" in the active Excel workbook (else End), and (2) checking that it is formatted correctly. In SQUID 2.50, this involves cycling through all the visible worksheets to find the text "SquidSampleData" in cell E1. When it finds that text, it then searches for the row containing the column-header data (formatted double-underline in the Excel worksheet). In a SampleData sheet unaffected by "offline" modification, the column-headings are in row 6.
  

' 09/03/25 -- Rewrite 204-overcount correction of 204/206 ratio & err to obviate problems
'             reliance on tot204cps-Bkrdcps being nonzero.  Instead of correcting the measured
'             204/206 for overcounts, calculate the ratio entirely from the 204, 206, & bkrd cps
'             columns.  Also, instead of just keeping the uncorrected 4/6 error, calculate rigorously
'             from the counting stats used in the corrected 4/6.  Also, instead of using the "fsFcell"
'             function, which relies on the possibly out-dated ColIndex sheet, specifically find the
'             required col-headers required for the cell addresses in the cell formulae.
' 09/04/10 -- Replace the "99" in "frSr(Frw, 1, Lrw, 99).Sort" by "fiEndCol(flHeaderRow(0))"
'             so that can deal with sample sheets with >=100 columns.
' 09/07/09 -- Major code-rewrite.  From the Sample sheet, keep only the relevant cols (for the common-Pb
'             index isotope and the radiogenic isotope) of:  7cor46, 8cor46, 4corcom6, 7corcom6, 8corcom6,
'             4corcom8, 7corcom8,4cor86, 7cor86, 4corppm6, 7corppm6, 8corppm6, 4corppm8, 7corppm8
'             after copying to the Grouped sheet.  Use only the piGrpDateType variable as an indication
'             of what age-type to group.