Now that Loop A has finally been completed, the code finishes off with the calculation of the remaining columns (SQUID 2.50 performs these calculations separately for the StandardData and SampleData sheets). The code continues:

    If (pbCanDriftCorr =TRUE) AND (pbStdsOnly = FALSE)
     
      [out-of-scope stuff]  
      
    End If

The next step is to calculate all LA-switched expression columns and cells. The two Boolean inputs are :

    LastEquations TRUE, TRUE --subroutine not documented, probably obsolete

