```
hash
----
kDSTAR (**h)
    compiler transform:
        { a: 1, **h, b: 2 }
        becomes:
        { a: 1 }.MergeSelf(Hash.Cast(h)).MergeSelf({ b: 2 })

variables / constants (vm)
--------------------------
kCLASS
kCOLON3
kFOR
kMODULE
tSTRING_DVAR
tBACK_REF
tCONSTANT
tCVAR
tFID
tGVAR
tIVAR
tNTH_REF

methods
-------
kCOLON2
kDEF
kDEFINED
kDOT / kANDDOT
kALIAS
kAMPER
kAPP_BEGIN
kAPP_END
kAREF
kASET
kBACKTICK / tXSTRING_BEG
kBIN_AND
kCASE / kWHEN
kCMP
kDIV
kDO / kLBRACE2
kDO_BLOCK / kLBRACE_ARG
kEQ
kEQQ
kGEQ
kGREATER
kLAMBDA
kLBRACK2 (aref)
kLEQ
kLESS
kLSHIFT
kMINUS
kMUL
kNEG
kNEQ
kNOTOP
kPERCENT
kPIPE
kPLUS
kPOW
kRSHIFT
kSUPER
kUMINUS
kUNDEF
kUPLUS
kXOR
kYIELD
tOP_ASGN ('&&' and '||' implemented)

parameters
----------
kDSTAR
kSTAR
tLABEL
tLABEL_END

regexp
------
tREGEXP_END
kMATCH
kNMATCH

types
-----
tIMAGINARY
tRATIONAL

???
---
k__ENCODING__
kBREAK <value>?
kNEXT  <value>?
kREDO
kRETRY
kRETURN
kENSURE
kRESCUE
kRESCUE_MOD
```