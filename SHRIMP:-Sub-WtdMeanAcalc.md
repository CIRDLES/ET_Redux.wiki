## SQUID 2.50 Sub: WtdMeanAcalc
 
This subroutine evaluates, **for the Standard**, the weighted mean (and associated parameters) of each relevant set of common-Pb corrected calibration constant values. This mean is the value to which all spot-by-spot calibration constants determined for the unknowns will be calibrated, and *all* spot-by-spot, 'directly-calculated daughter/parent dates' (i.e. 206Pb/238U and/or 208Pb/232Th as appropriate) are calculated from there, because SHRIMP (and secondary ion mass spectrometry in general) is an **indirect** dating technique. Thus this is a critical step.

### Usage  
  
WtdMeanAcalc BadSbm(), Adrift(), AdriftErr()
 
  
### Optional variables  
**BadSbm**: Array containing index numbers of spots for which 'bad' SBM values exist (e.g values lower than SBMzero). 
 
**Adrift**: Array of double-precision values arising from 'correction' of the measured calibration-constant values for secular drift associated with the duration of the analytical session (i.e. "Hours"). Currently out of scope.  
  
**AdriftErr**: Array of double-precision uncertainties associated with values arising from 'correction' of the measured calibration-constant values for secular drift associated with the duration of the analytical session (i.e. "Hours"). Currently out of scope.  

***  
### Definition of variables  
**Values of type Boolean**  
Std   
  
**Values of type Integer**  
k, SpotRow  
  
**Values of type String**  
t1, t2   
    
***  
The function commences with some setting up. NoUPbConstAutoReject is a user-defined Boolean that dictates whether SQUID 2.50 will be permitted to reject 'aberrant' calibration-constant values (according to its own conventions, and subject to its own rules) in order to calculate the 'best' weighted mean calibration-constant value. In practice, it is useful to allow SQUID 2.50 to identify and exclude its own rejections (i.e. user usually sets NoUPbConstAutoReject = FALSE), just to get an idea of which values it considers aberrant. Once the calculation is complete, the user has the authority to 'unreject' SQUID's outliers, and that option is frequently exercised. After all, the reference material is supposed to be isotopically homogeneous (as usually demonstrated by ID-TIMS data) and if the SHRIMP-derived population of calibration constants displays significant dispersion, then this is likely to be an instrumental effect which must be faithfully propagated to analyses of the unknowns. In some cases, rejections might be allowed to stand if there is independent evidence of (hopefully transient!) sub-optimal analytcial conditions, such as instability in the primary beam or secondary beam, or poor focus of the beam on the sample.  
  
pbCanDriftCorr is another user-defined Boolean that (if set to TRUE) instructs SQUID 2.50 to evaluate the spot-by-spot measured values of the calibration constants in terms of when they were acquired (during the course of the analytical session, typically described as "secular drift"). In practice, this can be quite a useful thing to be able to do, but at this stage of SQUID 3.0 development, it should be considered out-of-scope, and a working value of pbCanDriftCorr = FALSE should be assumed.    
  
    rw1 = plaFirstDatRw[-pbStd] --first row of StandardData  
    rwn = plaLastDatRw[-pbStd] --last row of StandardData  
    
    If NoUPbConstAutoReject = TRUE AND pbCanDriftCorr = FALSE  
      NoReject = TRUE  
    Else  
      NoReject = FALSE  
    End If  

As before, catch non-meaningful cases where NumDauPar has been set to 2, without the proper specification of a direct calibration-expression for the 'second' DauPar, via Task.saEqns[-2]:

    If NumDauPar = 2 AND Switch.DirectAltPD = TRUE AND Task.saEqns[-2] = "" --i.e. "null"  
      NumDauPar = 1  
    End If
  
Now a long 'For' loop, which runs once for each calibration-constant mean that needs to be calculated:  

    For DauParNum = 1 to NumDauPar 
    --7 and 8 indicate 204 overcounts from 207Pb and 208Pb respectively  
    
      If (k = 7) AND (piPb76col > 0) 
      --i.e. if ratio of interest ["207/206"] exists  
      
        t1 = ( ["207/206"] - Std_76 ) / ( sComm_74 - (Std_76 * sComm_64) )  
        --t1 will be placed in (StandardData) column ["204/206 (fr. 207)"]  
        
        t2 = ABS( ["207/206 %err"] * ["207/206"] / (["207/206"] - Std_76) )
        --t2 will be placed in (StandardData) column ["204/206 (fr. 207) %err"]  
        
      Elseif piPb86col > 0 --i.e. if ratio of interest ["208/206"] exists
        
        t1 = ( ["208/206"] - StdRad86fact * ["232Th/238U"] ) /  
             (sComm_84 - StdRad86fact * ["232Th/238U"] * sComm_64 )
        --t1 will be placed in (StandardData) column ["204/206 (fr. 208)"]  
        --note that there is no corresponding expression for t2 here  
      
      End If  
    
      PlaceFormulae t1, SpotRow, piaOverCts46Col[k]  
      
      If k = 7  
        PlaceFormulae t2, SpotRow, piaOverCts46ErrorCol[k]  
      End If  
      
      If k = 7  

        t1 = ["total 204 cts/sec"] - ["Bkrd cts/sec"] -  
             ["204/206 (fr. 207)"] * ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )  
        --t1 will be placed in (StandardData) column ["204 overcts/sec (fr. 207)"]  
      
      Else 

        t1 = ["total 204 cts/sec"] - ["Bkrd cts/sec"] -  
             ["204/206 (fr. 208)"] * ( ["total 206 cts/sec"] - ["Bkrd cts/sec"] )  
        --t1 will be placed in (StandardData) column ["204 overcts/sec (fr. 208)"]  
      
      End If  
      
      PlaceFormulae t1, SpotRow, piaOverCts4Col[k]  
      
      If k = 7  

        t1 = 100 * ( (1 - sComm_64 * ["204/206"]) /   
             (1 - sComm_64 * ["204/206 (fr. 207)"]) - 1 ) 
        --t1 will be placed in (StandardData) column ["7-corr 206Pb/238U const. delta%"]  
        --which should be RENAMED ["7-corr primary calib const. delta%"]. The old name  
        --is a hangover from when all calibration constants were 206Pb/238U. 
      
      Else 

        t1 = 100 * ( (1 - sComm_64 * ["204/206"]) /   
             (1 - sComm_64 * ["204/206 (fr. 208)"]) - 1 ) 
        --t1 will be placed in (StandardData) column ["8-corr 206Pb/238U const. delta%"]  
        --which should be RENAMED ["8-corr primary calib const. delta%"]. The old name  
        --is a hangover from when all calibration constants were 206Pb/238U. 
      
      End If  
      
      PlaceFormulae t1, SpotRow, piaCorrAdeltCol[k]  

    Next k

    End Sub  
