The next phase of Loop A does many of the remaining simple row-by-row calculations, followed by preparations for calculation of the key "column mean" values, which are in turn used in other row-by-row expressions. The incomplete Loop A proceeds as follows:  
  
    If pbStd = FALSE --Calculate a couple of "SampleData-only" columns:
      
      --Firstly ["7-corr204Pb/206Pb"]:  
      Term1 = Pb46cor7( ["207/206"], sComm64, sComm74, ["207corr206Pb/238UAge"] )  
      --recalling that subroutine "Pb46cor7" is defined in LudwigLibrary
      PlaceFormulae Term1, Frw, piPb46_7col, Lrw
      
      --Secondly ["8-corr204Pb/206Pb"]:  
      Term1 = Pb46cor8( ["208/206"], ["232Th/238U"], sComm64, sComm84, ["208corr206Pb/238UAge"] )  
      --recalling that subroutine "Pb46cor8" is defined in LudwigLibrary
      PlaceFormulae Term1, Frw, piPb46_8col, Lrw
      
    End If

The next step is to calculate ALL of the applicable **proportions** of common Pb (which in turn reflect all the permutations of index isotope (204-, 207-, and 208-corrected) and daughter-Pb isotope (206Pb and 208Pb, for Pb/U and Pb/Th respectively), firstly for the StandardData sheet and secondly for the SampleData sheet:
  
    If pbStd = TRUE --StandardData first  
      
      --First, fill column ["4-corr%com206"]:
      Term2 = 100 * sComm64 * ["204/206"]
      PlaceFormulae Term2, Frw, piStdCom6_4col, Lrw
      
      --Second, fill column ["7-corr%com206"]:
      Term2 = 100 * sComm64 * ["204/206 fr.207"]
      PlaceFormulae Term2, Frw, piStdCom6_7col, Lrw
      
      --Third, fill column ["8-corr%com206"]:
      Term2 = 100 * sComm64 * ["204/206 fr.208"]
      PlaceFormulae Term2, Frw, piStdCom6_8col, Lrw
      
      --Fourth, fill column ["4-corr%com208"]:
      Term2 = 100 * sComm84 / ["208/206"] * ["204/206"]
      PlaceFormulae Term2, Frw, piStdCom8_4col, Lrw
      
      --Fifth, fill column ["7-corr%com208"]:
      Term2 = 100 * sComm84 / ["208/206"] * ["204/206 fr.207"]
      PlaceFormulae Term2, Frw, piStdCom8_7col, Lrw

    Else --i.e. SampleData second
    
      --First, fill column ["4-corr%com206"], same as StandardData:
      Term2 = 100 * sComm64 * ["204/206"]
      PlaceFormulae Term2, Frw, piStdCom6_4col, Lrw
      
      --Second, fill column ["7-corr%com206"], different to StandardData:
      Term2 = 100 * sComm64 * ["7-corr204Pb/206Pb"]
      PlaceFormulae Term2, Frw, piStdCom6_7col, Lrw
      
      --Third, fill column ["8-corr%com206"], different to StandardData:
      Term2 = 100 * sComm64 * ["8-corr204Pb/206Pb"]
      PlaceFormulae Term2, Frw, piStdCom6_8col, Lrw
      
      --Fourth, fill column ["4-corr%com208"], same as StandardData:
      Term2 = 100 * sComm84 / ["208/206"] * ["204/206"]
      PlaceFormulae Term2, Frw, piStdCom8_4col, Lrw
      
    End If  

The next step is to calculate all the applicable **radiogenic** 208Pb/206Pb values. Note that SQUID 2.50 currently calculates **both** possible 208Pb/206Pb values (204-corrected and 207-corrected) for all analyses on the SampleData sheet, but only calculates (at most) **one** radiogenic 208Pb/206Pb value for the StandardData sheet. I don't see why this should be so: I think SQUID 3.0 should calculate both (and therefore that the If criteria below should be modified accordingly):  
  
    If pbStd = FALSE OR piStdCorrType = 0 --i.e. all SampleData,
    --plus StandardData when index isotope selected is 204Pb:  
    
      --First, prepare to fill column ["4-corr208Pb*/206Pb*"]:
      FinalTerm1 = ( ["208/206"] / ["204/206"] - sComm84 ) / ( 1 / ["204/206"] - sComm64)
      
      --Second, assemble the expression for column ["4-corr208Pb*/206Pb* %err"]:
      If pbStd = TRUE  
        
        Term5 = ( (["208/206 %err"] / 100 * ["208/206"])^2 +
          (StdRadPb86 * sComm64 - sComm84)^2 * (["204/206 %err"] / 100 * ["204/206"])^2 )  
          / (1 - sComm64 * ["204/206"])  
        FinalTerm2 = 100 * sqrt( Term5 ) / abs( StdRadPb86 )  
        
        --Now place the FinalTerm1 and 2 formulae for ["4-corr208Pb*/206Pb*"] and  
        ["4-corr208Pb*/206Pb* %err"] respectively:
        OutpCol = ["4-corr208Pb*/206Pb*"]
        PlaceFormulae FinalTerm1, Frw, OutpCol, Lrw 
        PlaceFormulae FinalTerm2, Frw, 1 + OutpCol, Lrw
        
      Else  
        
        Term5 = ( (["208/206 %err"] / 100 * ["208/206"])^2 +
          (["4-corr208Pb*/206Pb*"] * sComm64 - sComm84)^2 * (["204/206 %err"] / 100 * ["204/206"])^2 )  
          / (1 - sComm64 * ["204/206"])  
        FinalTerm2 = 100 * sqrt( Term5 ) / abs( ["4-corr208Pb*/206Pb*"] )  
        
        --Now place the FinalTerm1 and 2 formulae for ["4-corr208Pb*/206Pb*"] and  
        ["4-corr208Pb*/206Pb* %err"] respectively:
        OutpCol = ["4-corr208Pb*/206Pb*"]
        PlaceFormulae FinalTerm1, Frw, OutpCol, Lrw 
        PlaceFormulae FinalTerm2, Frw, 1 + OutpCol, Lrw
        
      End If
        
    End If

    If pbStd = FALSE OR piStdCorrType = 1 --i.e. all SampleData,
    --plus StandardData when index isotope selected is 207Pb:  
    
      --First, prepare to fill column ["7-corr208Pb*/206Pb*"]:
      If pbStd = TRUE  
      
        FinalTerm1 = ( ["208/206"] / ["204/206 fr.207"] - sComm84 ) / 
          ( 1 / ["204/206 fr.207"] - sComm64)  
      
      Else
      
        FinalTerm1 = ( ["208/206"] / ["7-corr204Pb/206Pb"] - sComm84 ) / 
          ( 1 / ["7-corr204Pb/206Pb"] - sComm64)  
      
      End If  
      
      --Second, assemble the expression for column ["7-corr208Pb*/206Pb* %err"]:
      If pbStd = TRUE  
        --assemble 10 arguments for separate subroutine StdPb86radCor7per:
        Term5 = ["208/206"],["208/206 %err"], ["207/206"],["207/206 %err"], StdRadPb86,
          ["204/206 fr.207"], Std_76, sComm64, sComm74, sComm84  
        FinalTerm2 = StdPb86radCor7per( Term5 )  
        --subroutine StdPb86radCor7per to be documented separately  
        
        --Now place the FinalTerm1 and 2 formulae for ["7-corr208Pb*/206Pb*"] and  
        ["7-corr208Pb*/206Pb* %err"] respectively:
        OutpCol = ["7-corr208Pb*/206Pb*"]
        PlaceFormulae FinalTerm1, Frw, OutpCol, Lrw 
        PlaceFormulae FinalTerm2, Frw, 1 + OutpCol, Lrw
        
      Else --and assuming ["Total206Pb/238U"] and ["207corr206Pb/238UAge"] both exist 
        
        --assemble 10 arguments for separate AND DIFFERENT subroutine Pb86radCor7per:
        Term5 = ["208/206"],["208/206 %err"], ["207/206"],["207/206 %err"], ["Total206Pb/238U"],
          ["Total206Pb/238U %err"],["207corr206Pb/238UAge"], sComm64, sComm74, sComm84  
        FinalTerm2 = Pb86radCor7per( Term5 )  
        --subroutine Pb86radCor7per to be documented separately  
        
        --Now place the FinalTerm1 and 2 formulae for ["7-corr208Pb*/206Pb*"] and  
        ["7-corr208Pb*/206Pb* %err"] respectively:
        OutpCol = ["7-corr208Pb*/206Pb*"]
        PlaceFormulae FinalTerm1, Frw, OutpCol, Lrw 
        PlaceFormulae FinalTerm2, Frw, 1 + OutpCol, Lrw
        
      End If
      
    End If