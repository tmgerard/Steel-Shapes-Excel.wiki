# AISC Database (v15.0) Structural T-Shape Properties

| Property             | WT-Shapes   | ST-Shapes   | MT-Shapes   |
| :------------------- | :---------: | :---------: | :---------: |
| Type                 | X           | X           | X           |
| EDI_Std_Nomenclature | X           | X           | X           |
| AISC_Manual_Label    | X           | X           | X           |
| T_F                  | X           | X           | X           |
| W                    | X           | X           | X           |
| A                    | X           | X           | X           |
| d                    | X           | X           | X           |
| ddet                 | X           | X           | X           |
| Ht                   |             |             |             |
| h                    |             |             |             |
| OD                   |             |             |             |
| bf                   | X           | X           | X           |
| bfdet                | X           | X           | X           |
| B                    |             |             |             |
| b                    |             |             |             |
| ID                   |             |             |             |
| tw                   | X           | X           | X           |
| twdet                | X           | X           | X           |
| twdet/2              | X           | X           | X           |
| tf                   | X           | X           | X           |
| tfdet                | X           | X           | X           |
| t                    |             |             |             |
| tnom                 |             |             |             |
| tdes                 |             |             |             |
| kdes                 | X           | X           | X           |
| kdet                 | X           | X           | X           |
| k1                   |             |             |             |
| x                    |             |             |             |
| y                    | X           | X           | X           |
| eo                   |             |             |             |
| xp                   |             |             |             |
| yp                   | X           | X           | X           |
| bf/2tf               | X           | X           | X           |
| b/t                  |             |             |             |
| b/tdes               |             |             |             |
| h/tw                 | X           | X           | X           |
| h/tdes               |             |             |             |
| D/t                  | X           | X           | X           |
| Ix                   | X           | X           | X           |
| Zx                   | X           | X           | X           |
| Sx                   | X           | X           | X           |
| rx                   | X           | X           | X           |
| Iy                   | X           | X           | X           |
| Zy                   | X           | X           | X           |
| Sy                   | X           | X           | X           |
| ry                   | X           | X           | X           |
| Iz                   |             |             |             |
| rz                   |             |             |             |
| Sz                   |             |             |             |
| J                    | X           | X           | X           |
| Cw                   | X           | X           | X           |
| C                    |             |             |             |
| Wno                  |             |             |             |
| Sw1                  |             |             |             |
| Sw2                  |             |             |             |
| Sw3                  |             |             |             |
| Qf                   |             |             | X           |
| Qw                   |             |             | X           |
| ro                   | X           | X           | X           |
| H                    | X           | X           | X           |
| tan(&alpha;)         |             |             |             |
| Iw                   |             |             |             |
| zA                   |             |             |             |
| zB                   |             |             |             |
| zC                   |             |             |             |
| wA                   |             |             |             |
| wB                   |             |             |             |
| wC                   |             |             |             |
| SwA                  |             |             |             |
| SwB                  |             |             |             |
| SwC                  |             |             |             |
| SzA                  |             |             |             |
| SzB                  |             |             |             |
| SzC                  |             |             |             |
| rts                  |             |             |             |
| ho                   |             |             |             |
| PA                   | X           |             |             |
| PA2                  |             |             |             |
| PB                   | X           |             |             |
| PC                   | X           |             |             |
| PD                   | X           |             |             |
| T                    |             |             |             |
| WGi                  | X           | O           | O           |
| WGo                  | O           |             | O           |

**Notes**

See the AISC Shapes Database spreadsheet for definitions of each property.
      
&alpha; will be troublesome in VBA as it cannot be declared a constant. The Unicode string will have to be created &alpha; = ChrW(945) in VBA

X = All shapes have the given property

O = Some Shapes have the given property

Blank = No shapes have the given property