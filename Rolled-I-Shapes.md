# AISC Database (v15.0) I-Shape Member Section Properties

| Property             | W-Shapes    | S-Shapes    | M-Shapes    | HP-Shapes   |
| :------------------- | :---------: | :---------: | :---------: | :---------: |
| Type                 | X           | X           | X           | X           |
| EDI_Std_Nomenclature | X           | X           | X           | X           |
| AISC_Manual_Label    | X           | X           | X           | X           |
| T_F                  | X           | X           | X           | X           |
| W                    | X           | X           | X           | X           |
| A                    | X           | X           | X           | X           |
| d                    | X           | X           | X           | X           |
| ddet                 | X           | X           | X           | X           |
| Ht                   |             |             |             |             |
| h                    |             |             |             |             |
| OD                   |             |             |             |             |
| bf                   | X           | X           | X           | X           |
| bfdet                | X           | X           | X           | X           |
| B                    |             |             |             |             |
| b                    |             |             |             |             |
| ID                   |             |             |             |             |
| tw                   | X           | X           | X           | X           |
| twdet                | X           | X           | X           | X           |
| twdet/2              | X           | X           | X           | X           |
| tf                   | X           | X           | X           | X           |
| tfdet                | X           | X           | X           | X           |
| t                    |             |             |             |             |
| tnom                 |             |             |             |             |
| tdes                 |             |             |             |             |
| kdes                 | X           | X           | X           | X           |
| kdet                 | X           | X           | X           | X           |
| k1                   | X           |             | X           | X           |
| x                    |             |             |             |             |
| y                    |             |             |             |             |
| eo                   |             |             |             |             |
| xp                   |             |             |             |             |
| yp                   |             |             |             |             |
| bf/2tf               | X           | X           | X           | X           |
| b/t                  |             |             |             |             |
| b/tdes               |             |             |             |             |
| h/tw                 | X           | X           | X           | X           |
| h/tdes               |             |             |             |             |
| D/t                  |             |             |             |             |
| Ix                   | X           | X           | X           | X           |
| Zx                   | X           | X           | X           | X           |
| Sx                   | X           | X           | X           | X           |
| rx                   | X           | X           | X           | X           |
| Iy                   | X           | X           | X           | X           |
| Zy                   | X           | X           | X           | X           |
| Sy                   | X           | X           | X           | X           |
| ry                   | X           | X           | X           | X           |
| Iz                   |             |             |             |             |
| rz                   |             |             |             |             |
| Sz                   |             |             |             |             |
| J                    | X           | X           | X           | X           |
| Cw                   | X           | X           | X           | X           |
| C                    |             |             |             |             |
| Wno                  | X           | X           | X           | X           |
| Sw1                  | X           | X           | X           | X           |
| Sw2                  |             |             |             |             |
| Sw3                  |             |             |             |             |
| Qf                   | X           | X           | X           | X           |
| Qw                   | X           | X           | X           | X           |
| ro                   |             |             |             |             |
| H                    |             |             |             |             |
| tan(&alpha;)         |             |             |             |             |
| Iw                   |             |             |             |             |
| zA                   |             |             |             |             |
| zB                   |             |             |             |             |
| zC                   |             |             |             |             |
| wA                   |             |             |             |             |
| wB                   |             |             |             |             |
| wC                   |             |             |             |             |
| SwA                  |             |             |             |             |
| SwB                  |             |             |             |             |
| SwC                  |             |             |             |             |
| SzA                  |             |             |             |             |
| SzB                  |             |             |             |             |
| SzC                  |             |             |             |             |
| rts                  | X           | X           | X           | X           |
| ho                   | X           | X           | X           | X           |
| PA                   | X           | X           | X           | X           |
| PA2                  |             |             |             |             |
| PB                   | X           | X           | X           | X           |
| PC                   | X           | X           | X           | X           |
| PD                   | X           | X           | X           | X           |
| T                    | X           | X           | X           | X           |
| WGi                  | X           | X           | X           | X           |
| WGo                  | O           |             |             |             |

**Notes**

See the AISC Shapes Database spreadsheet for definitions of each property.
      
&alpha; will be troublesome in VBA as it cannot be declared a constant. The Unicode string will have to be created &alpha; = ChrW(945) in VBA

X = All shapes have the given property

O = Some Shapes have the given property

Blank = No shapes have the given property