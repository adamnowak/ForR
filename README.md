# ForR
=REGEXREPLACE(A2,"\(\b[A-Z][a-z]*(?:\s(?:and\s)?[A-Z][a-z]*|,\s[A-Z][a-z]*)*\)|\d+","<>",0,1)
=COUNTIF($D$2:$D$100, D2)
