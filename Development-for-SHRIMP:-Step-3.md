**2016.03.29**

### Step 3: Calculation of simple ratios of measured species ###
  
The next step is to calculate "isotopic ratios", which in this context refers strictly to ratios in which both the numerator and the denominator correspond to **species which have been directly measured**.  
  
For each analysis/fraction, the data initially needed are:  
  
1. NetPkCps (brought forward from Step 2), as an array of size [Nscans, Nspecies] i.e. 6 x 10 in the demo XML.  
2. time_stamp_sec (harvested from XML), as an array of size [Nscans, Nspecies] i.e. 6 x 10 in the demo XML.  
  
This routine uses the index of the species constituting the numerator (denoted NUM) and the index of the species constituting the denominator (denoted DEN). It is useful to subset the time_stamp_sec array into vectors (of length Nscans) corresponding to NUM and DEN:  

    For j = 1 to Nscans [in time order, from  first to last]  
      For k = 1 to Nspecies [in SHRIMP acquisition order, usually ascending mass]   
        If k = NUM  
          time_stamp_NUM[j] = time_stamp_sec[j, k]  
        Elseif k = DEN  
          time_stamp_DEN[j] = time_stamp_sec[j, k]  
        End If  
      Next k  
    Next j  
   
At the start, background-corrected total counts are computed for each (using NetPkCps), and the number of scans counted, to determine whether the default calculation method (Dodson interpolation) is applicable:  
  
	TotCtsNUM = 0  
	TotCtsDEN = 0  
	  
	For j = 1 to Nscans  
	  TotCtsNUM = TotCtsNUM + ( NetPkCps[j, NUM] * count_time_sec[NUM] )  
	  TotCtsDEN = TotCtsDEN + ( NetPkCps[j, DEN] * count_time_sec[DEN] )  
	Next j  
  
	Ndod = Nscans - 1  
  
There are two situations in which Dodson interpolation will not be attempted:  
  
1. Single-scan data (i.e. Ndod = 0)  
2. **At least one** of the numerator or the denominator is characterised by very low counts (an arbitrary cut-off of 32 is used for **total counts**).  
  
In these situations, interpolated times, values and fractional errors of ratios are either assumed or calculated arithmetically as follows:  
  
	If (TotCtsNUM < 32 Or TotCtsDEN < 32 Or Ndod = 0)  
	  
	  If TotCtsNUM = 0  
	    RatioVal = 1E-32 --declared as SQUID's constant "tiny" value  
	    RatioFractErr = 1  
	  Elseif TotCtsDEN = 0  
	    RatioVal = 1E+16  
	    RatioFractErr = 1  
	  Else  
	    RatioVal = ( TotCtsNUM / count_time_sec[NUM] ) /  
	               ( TotCtsDEN / count_time_sec[DEN] )  
	    RatioFractErr = sqrt( 1 / Abs(TotCtsNUM) + 1 / Abs(TotCtsDEN) )
	  End If
	
      FirstNUM = min ( time_stamp_NUM )  
      FirstDEN = min ( time_stamp_DEN )  
      LastNUM = max ( time_stamp_NUM )  
      LastDEN = max ( time_stamp_DEN )  
       
	  --Define RatioInterpTime, InterpRatVal, RatValFerr as vectors of length 1  
       
	  RatioInterpTime(1) = ( min(FirstNUM, FirstDEN) + max(LastNUM, LastDEN) ) / 2  
	  InterpRatVal(1) = RatioVal  
	  RatValFerr(1) = RatioFractErr  
  
	  --(Write these three values in consecutive columns in 'row 1' for the  
	  --analysis/run, and exit this routine: bypass the rest of Step 3)  
	End If  
  
In most 'normal' geochronology datasets, the only species with a count-rate routinely low enough to meet the above criterion is 204Pb, so the above code is usually only invoked to calculate ratios involving 204Pb. In the demo XML, only only 'ratio of interest' involving 204Pb is 204/206... and even then, it is possible that some analyses/fractions will contain sufficient 204Pb (TotCtsNUM > 32) to skip this section of the code, and proceed to Dodson interpolation. 

**The rest of Step 3 pertains only to data satisfying (TotCtsNUM >= 32 And TotCtsDEN >= 32 And Ndod > 0)**.  
  
PkF is defined as a vector of length Ndod. It is populated with the time elapsed between the first and second-measured peaks during scan j, as a proportion of the inter-scan time of the first measured peak (i.e. between scan j and scan j+1), as follows:    
  
    For j = 1 to Ndod    
      If FirstNUM > FirstDEN  
        PkF[j] = ( time_stamp_NUM[j] - time_stamp_DEN[j] ) /  
                 ( time_stamp_DEN[j+1] - time_stamp_DEN[j] )
      Else  
        PkF[j] = ( time_stamp_DEN[j] - time_stamp_NUM[j] ) /  
                 ( time_stamp_NUM[j+1] - time_stamp_NUM[j] )
      End If  
    Next j  
   
Some mean values are calculated for later use:  
  
    AvPkF = average(PkF)  
    AvF1 = ( 1 - AvPkF ) / 2  
    AvF2 = ( 1 + AvPkF ) / 2  
    AvRhoIJ = ( 1 - AvPkF ^ 2 ) / ( 1 + AvPkF ^ 2 ) / 2  
  

