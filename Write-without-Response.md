## Core 6.1, Vol 3, Part G
<img width="590" height="231" alt="image" src="https://github.com/user-attachments/assets/7fe9bbbf-a7a7-426c-a05a-a66ece1184b4" />

Core 6.1 does not define "long characteristic" as such, but Write Long Characteristic procedure suggests it is longer than can be written using ATT_WRITE_REQ PDU:

<img width="589" height="110" alt="image" src="https://github.com/user-attachments/assets/3ab40045-99d7-403b-8591-c9df46f19ad7" />

## Core 6.1, Vol 3, Part F
<img width="611" height="143" alt="image" src="https://github.com/user-attachments/assets/2ca3a3ea-0467-4ccc-aca2-6ed7ad66809e" />


## Core 6.1, Vol 6, Part B, 2.4
Data Physical Channel PDU

<img width="629" height="169" alt="image" src="https://github.com/user-attachments/assets/747f0a66-2f34-4106-a42c-645e71ef0cd0" />

16/24 bit header length is determined by CP bit, indicating presence of CTEInfo octet.

<img width="604" height="137" alt="image" src="https://github.com/user-attachments/assets/8ec77df4-fb44-4d65-9170-59cfd9b154bd" />

Length is 8 bits, but payload is limited by MIC even if not present:

<img width="597" height="68" alt="image" src="https://github.com/user-attachments/assets/be35b142-0358-4b57-881b-bb8157c113ab" />

