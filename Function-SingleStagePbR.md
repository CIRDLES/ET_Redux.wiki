## SQUID 2.50 Function: SingleStagePbR
 
This subroutine (which is solely for **Grouped-sample sheets** in Group Me sequences where **pbGrpCommPbSpecific = FALSE**) determines a chosen single-stage common-Pb ratio (206Pb/204Pb, 207Pb/204Pb, or 208Pb/204Pb) corresponding to a specified TargetAge (in Ma). 

For Squid3, an obvious enhancement would be to determine **all three** common-Pb ratios for a specified TargetAge, and output the results to an array, to save invoking the function each time a different ratio is needed.

In functional terms, the following is a transcription of the arithmetic I documented in a Comment on Squid3 issue 81: https://github.com/CIRDLES/Squid/issues/81#issuecomment-453402471. None of the arithmetic has been changed


### Usage  
  
SingleStagePbR( TargetAge, WhichRatio )  
  
### Mandatory variables  
**TargetAge**: Double-precision value of the specified age (with units Ma).  
**WhichRatio**: Integer index number of the desired common-Pb ratio (see below). 

***  
In SQUID 2.50, most of the work is done by subroutine "CalcPbgrowthParams", but the arithmetic is so trivial, I will just write it here. The [Stacey-Kramers model](http://dx.doi.org/10.1016/0012-821X(75)90088-6) approximates Pb-isotope evolution of the bulk Earth since 3700 Ma. The idea is that if you can guesstimate the crystallisation age of a mineral, you can approximate the isotopic composition of the non-radiogenic "initial Pb" incorporated into its lattice at the time of crystallisation. Of course, the abundance of that non-radiogenic component can be inferred by the abundance on non-radiogenic 204Pb.

The terrestrial Pb evolution model parameters used by Isoplot correspond to the **middle row of Table 8 (top of p. 216)**. The model has six relevant parameters, specified below as Parameter = Variable name = double-precision value:

1. 206Pb/204Pb = SK_Alpha0 = 11.152
2. 207Pb/204Pb = SK_Beta0 = 12.998
3. 208Pb/204Pb = SK_Gamma0 = 31.23
4. 238U/204Pb = SK_Mu = 9.74
5. 232Th/238U = SK_KappaMu = 3.78
6. Start age (Ma) = SK_StartAge = 3700.0

Ludwig does the calculations according to the index WhichRatio, where the target ratios are indexed as follows (note that the associated parent nuclides are 238U, 235U, 232Th, in that order):

206Pb/204Pb = 0 
207Pb/204Pb = 1
208Pb/204Pb = 2

He then constructs a some 3-element (**and zero-addressed!!**) vectors for the calculations. Firstly, decay constants (units Ma^-1)

    PbLambda = [Lambda238Ma,  Lambda235Ma,  Lambda232Ma]

Then present-day ratios of parent nuclides according to the model ParRat = [238U/238U, 238U/235U, 238U/232Th], so where Uratio = present-day 238U/235U = 137.88:

    ParRat = [1,  Uratio,  ( 1 / SK_KappaMu )] 

Then starting Pb-isotope ratios (i.e. at 3700 Ma):

    PbR0 = [SK_Alpha0,  SK_Beta0,  SK_Gamma0]

Then MuIsh, which is the ratio of Mu to the parent nuclide ratio (MuIsh = SK_Mu / ParRat):

    MuIsh = [SK_Mu, ( SK_Mu / Uratio ), ( SK_Mu * SK_KappaMu )]

And finally the exponent term PbExp, combining SK_StartAge and the relevant decay constant:

    PbExp = [exp( SK_StartAge * Lambda238Ma ),  exp( SK_StartAge * Lambda235Ma ), 
       exp( SK_StartAge * Lambda232Ma )]

Once all these data are assembled, it's easy to calculate the corresponding 3-element vector SingleStagePbR. The sole input is a double-precision TargetAge (in Ma!!; first calculate an Eterm, and then the corresponding SingleStagePbR:

    For i = 0 to 2

      Eterm[i] = TargetAge * PbLambda[i]
      SingleStagePbR[i] = PbR0[i] + MuIsh[i] * ( PbExp[i] - exp( Eterm[i] ) )

    Next i

Output is a 3-element vector of model [206Pb/204Pb, 207Pb/204Pb, 208Pb/204Pb] corresponding to TargetAge, as per Stacey & Kramers (1975).