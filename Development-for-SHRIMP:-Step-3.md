**2016.03.29**

### Step 3: Calculation of simple ratios of measured species ###
For each analysis/fraction, we have thus far generated a matrix of data comprising Nscans (= 6 in demo XML) measurements at each of Nspecies (= 10 in demo XML) nuclides, for a total of 60 "peak" measurements. For each of these peaks, the previously calculated values of interest (from Step 2) can be defined as:

    For j = 1 to Nspecies [in mass order from lowest to highest]  
      For k = 1 to Nscans [in time order from  first to last]  
        NetPkCps[j, k] = 'total counts at mass'[j, k]  
        time_stamp_sec[j, k] = 'total SBM counts'[j, k]  
      Next k  
    Next j  

The next step is to calculate "isotopic ratios", which in this context refers strictly to ratios in which both the numerator and the denominator correspond to species which have been directly measured. No additional arithmetic of any kind is performed at this step. Values brought forward from Step 2 are NetPkCps[Nspecies, Nscans] and time_stamp_sec[Nspecies, Nscans]
   
Species are measured in mass order, and as in previous step, are indexed accordingly (i.e. in the demo XML, species 196Zr2O = index 1, species 204Pb = index 2, species background = index 3, …, species 270UO2 = index 10). This routine uses the index of the species constituting the low-mass peak (denoted LM), the index of the species constituting the high-mass peak (denoted HM), and a Boolean indicating whether the low-mass peak is the numerator.  
  
At the start, background-corrected total counts are computed for the numerator and denominator using NetPkCps[Nspecies, Nscans], to determine whether the default calculation method (Dodson interpolation) is applicable.  
  
	TotNumerCts = 0  
	TotDenomCts = 0  
	  
	If (species LM is numerator)  
	  For j = 1 to Nscans  
		TotNumerCts = TotNumerCts + ( NetPkCps[LM, j] * count_time_sec[LM] )  
		TotDenomCts = TotDenomCts + ( NetPkCps[HM, j] * count_time_sec[HM] )  
	  Next j  
	Else  
	  For j = 1 to Nscans  
		TotNumerCts = TotNumerCts + ( NetPkCps[HM, j] * count_time_sec[HM] )  
		TotDenomCts = TotDenomCts + ( NetPkCps[LM, j] * count_time_sec[LM] )  
	  Next j  
	End If  
  
	Ndod = Nscans - 1  
  
There are two situations in which Dodson interpolation will not be attempted: (1) single-scan data (i.e. Ndod = 0); and (2) cases where one of the numerator or the denominator is characterised by very low counts (an arbitrary cut-off of 32 is used for *total counts*). In these cases, values and fractional errors of the ratios are either assumed or calculated arithmetically as follows:  
  
	If (TotNumerCts < 32 Or TotDenomCts < 32 Or Ndod = 0)  
	  
	  If TotNumerCts = 0  
		RatioVal = Tiny  
		RatioFractErr = 1  
	  Elseif TotDenomCts = 0  
		RatioVal = 1E+16  
		RatioFractErr = 1  
	  Else  
		  
		If (species LM is numerator)
		  RatioVal = ( TotNumerCts / count_time_sec[LM] ) /  
					 ( TotDenomCts / count_time_sec[HM] )  
		Else  
		  RatioVal = ( TotNumerCts / count_time_sec[HM] ) /  
					 ( TotDenomCts / count_time_sec[LM] )  
		End If  
		  
		RatioFractErr = sqrt( 1 / Abs(TotNumerCts) + 1 / Abs(TotDenomCts) )
	  End If
	
	--Define RatioInterpTime, InterpRatVal, RatValFerr as vectors of length 1  
	--Assuming time_stamp_sec is addressable as (Nspecies, Nscans):
	  
	  RatioInterpTime(1) = ( time_stamp_sec[LM, 1] + time_stamp_sec[HM, Nscans] ) / 2
	  InterpRatVal(1) = RatioVal  
	  RatValFerr(1) = RatioFractErr  
  
	  --(Write these three values in consecutive columns in 'row 1' for the  
	  --analysis/run, and exit this routine: bypass the rest of Step 3)  
	End If  
  
In most 'normal' geochronology datasets, the only ratio routinely calculated in this way is 204Pb/206Pb, and even then, some analyses will contain sufficient 204Pb (TotNumerCts > 32) to skip this section of the code, and proceed to Dodson interpolation. But in the demo XML, most (possibly all) 204/206 values should be computable using the above code.
