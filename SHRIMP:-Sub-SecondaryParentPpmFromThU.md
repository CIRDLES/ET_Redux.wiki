## SQUID 2.50 Sub: SecondaryParentPpmFromThU   
The subroutine evaluates, on an analysis-by-analysis basis, the 'secondary parent' (Th or U) ppm concentration, based on a previously-calculated 'primary parent' (U or Th) ppm value and a previously-calculated 232Th/238U value. (U-Pb geochron Tasks only.)  

**Note** that unlike other SQUID 2.50 expressions implemented thus far, SQUID 2.50 constructs this result as an 'Excel equation' that is placed in the target cell via PlaceFormulae. In Excel, this obviously means the output updates whenever any of the inputs update. Given that SQUID 3.0 won't have these sorts of 'moving parts', perhaps it's best if I simply specify the expression constructed by PlaceFormulae.
  
### Usage  
  
SecondaryParentPpmFromThU(Std, SpotRow)
  
### Mandatory variables  
**Std**: Boolean input which dictates, for each specific invocation of SecondaryParentPpmFromThU, whether the analysis is that of a 'primary-ratio' reference material, or not.   
  
**SpotRow**: Index number of the output-row, to which the value calculated by SecondaryParentPpmFromThU is to be written.  
  
***  
### Definition of variables  
**Values of type Boolean**  
Std   
  
**Values of type Integer**  
c, p, SpotRow  
  
**Values of type String**  
t1   
    
***  
The function of the subroutine is paraphrased as follows:  

    --Recalling that Std = -1 if TRUE, 0 if FALSE, use 
    --p and c to define sheet/column for output, and then 
    p = -Std  
    
    If pbUconcStd = TRUE --i.e. concentration material constrains U(ppm)
      c = piaPpmThcol[p] --i.e. 'secondary element' column
    Elseif pbThconcStd = TRUE --i.e concentration material constrains Th(ppm)
      c = piaPpmUcol[p] --i.e. 'secondary element' column  
    End If  
  
Note that the above expression from c is constructed so that c is only assigned if pbUconcStd = TRUE OR pbThconcStd = TRUE. In SQUID 2.50, it is possible to specify (via checkbox) "No U or Th concentration standard", which presumably sets both pbUconcStd = FALSE AND pbThconcStd = FALSE, and which in this situation would presumably ensure that c is not calculated. And in fact, the subroutine only continues if the three relevant columns have been satisfactorily identified:
          
    If piaTh2U8col[p] > 0 AND piaPpmUcol[p] > 0 AND piaPpmThcol[p] > 0  
    --i.e. column-indices for 232Th/238U AND Uppm AND Thppm (respectively)  
    --are non-zero (i.e. they exist), then define string t1:  
      
      If pbUconcStd = TRUE  
        t1 = ["ppmU"] * ["232Th/238U"] / 1.033
      ElseIf pbThconcStd = TRUE  
        t1 = ["ppmTh"] / ["232Th/238U"] * 1.033  
      End If  
      --see notes about 'magic number' 1.033 below
      
      PlaceFormulae "= t1", SpotRow, c
      --subroutine placing formula-string in cell defined by  
      --row SpotRow and column c  
    End If  
    
    End Sub
  
The placed formula contains a mysterious 'magic number' 1.033, which will need to be retained in the initial instance, for the purpose of SQUID 2.50 vs SQUID 3.0 comparisons. But I have done some work unpacking it, and it appears to be the product of (1) the ratio of the masses of the U and Th 'isotopes of interest' (i.e. 238 and 232 respectively), and (2) the abundance of 238U as a proportion of 'total' U(ppm), which in turn reflects a 'constant' value for present-day 238U/235U of 137.88 (e.g. Steiger & Jaeger, 1977). Basically:  

    1.033 = (238/232) * [Present 238U/235U] / ([Present 238U/235U] - 1)
    --where [Present 238U/235U] = 137.88.  
  
The snag is that no record survives regarding **how** Steiger & Jaeger (1977) arrived at 137.88, and more recent triple-spiked ID-TIMS measurements (Hiess et al., 2012) instead indicate a value near 137.82. The main point is that the user should be able to specify their preferred value of [Present 238U/235U], and therefore that 'magic numbers' like 1.033 should not be hard-wired into the production version of SQUID: the above expansion should be used instead.  