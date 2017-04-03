Most SQUID 2.50 documentation to date has focused on elucidation and documentation of code relating to arithmetical procedures in SQUID 2.50. Thus far, the logical sequence in which these calculations are performed has been largely neglected, and this page is aimed at filling the gap, at least partially.  

This page contains a synopsis of the SQUID 2.50 VBA subroutine 'SquidGeochron', which Ludwig described as the 'master procedure for processing raw-data PD or XML files for U-Pb geochronology'

## Prerequisites
SquidGeochron assumes the presence of a valid Prawn Data XML file, including measurements of U, Th and Pb species appropriate for U-Pb geochronology. It also assumes the existence of a Task (species-matched to the XML file) with sound syntax, and which is appropriate to conduct data processing.  
  
## Initial steps  
The subroutine begins by reading user-defined Preferences (predominantly Boolean), mostly related to calculation type. In terms of the options implemented in Calamari to date (April 2017), this encompasses the selection of 'linear regression' versus 'spot average' as methods for determining the 'spot-mean' of inter-scan, Dodson-interpolated ratio values.  

This is followed by the subroutine CondenseRawData, which in its early stages invokes subroutines InhaleRawData and ParseXML. These two subroutines parse the XML file according to a static schema hard-wired in SQUID 2.50, and Jim Bowring has already developed a superior parser. The latter part of CondenseRawData is equivalent to the calculations already described herein as SHRIMP: Step 1.

Returning from CondesneRawData to SquidGeochron, the next subroutine is EqnDetails, which parses the selected Task in order to identify the 'ratios of interest' and their numerator-denominator species, the peak-order for these species, 