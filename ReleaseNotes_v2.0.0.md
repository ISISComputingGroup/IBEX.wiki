# TODO as part of this release

## LARMOR
* For ticket #1002 (add GALIL IOCs 09 and 10):
In the LARMOR `globals.txt` file, there was a line setting the `MTRCTRL` macro of CONEXAGP to 09 (this would conflict with GALIL 09), but this line was commented out. The macro value has changed to something higher, with a note in a comment.
There are two other Settings files in LARMOR that refer to `MTR09`, which presumably would need updating:
      NDXLARMOR\configurations\configurations\larmor_SEMSANS\blocks.xml (lines 53 and 65)
      NDXLARMOR\Python\LSS\Setup_CONEXAGP.py (multiple lines)

## IMAT
* For ticket #1002 (add GALIL IOCs 09 and 10):
In the `globals.txt` file, there is a line setting the `MTRCTRL` macro of PIMOT_01 to 09 (this would conflict with GALIL 09), and needs to be changed to something higher than 10. There doesn't seem to be any other files in the IMAT Settings folder which refer to MTR09 or MTR10.

# Changes since previous version

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|  [#1223](https://github.com/ISISComputingGroup/IBEX/issues/1223) | Patch | Fix memory leak in IOC Log Server |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality