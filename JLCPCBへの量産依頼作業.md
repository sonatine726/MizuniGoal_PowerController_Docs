

## selftest.ps1のNG結果集
 

D:\Work\HatakeHottoke\MizuniGoal\PowerController\Software\mizunigoal_pc_fw_v0.2.0-selftest_src\mizunigoal_pc_fw_v0.2.0-selftest_src\tools> powershell -ExecutionPolicy Bypass -File .\selftest.ps1 -Flash ..\fw\mizunigoal_pc_v0.2.0_production.bin
NOTE: no -Csv given, so board numbers restart at 1 and nothing is
      recorded. In production always run with -Csv run.csv.


=============  BOARD No. 1  =============
Flashing ..\fw\mizunigoal_pc_v0.2.0_production.bin ...
  programmed and verified
Waiting 3500 ms for the board to run its self-test ...

  board no.  1
  firmware v0.2.0   layout 1
  board UID  2033365839315006003E004C
  VBUS 23.88 V   Vout 23.96 V   TH1 27.0 C   TH2 27.2 C
  EN at boot 11 mV   EN running 2764 mV
  Vout rise  80% 43 ms   90% 48 ms   (window 30-80 ms)
  (cold boot)

    1  VBUS range             ok
    2  Q6 clamps EN           ok
    3  TH1 at ambient         ok
    4  TH2 at ambient         ok
    5  TH1/TH2 agree          ok
    6  chopper idle          FAIL  R36/R37, or Q4/Q5 shorted
    7  EN_FB reads back       ok
    8  EN level running       ok
    9  Vout rise time         ok
   10  Vout follows VBUS      ok
   11  no fault raised        ok

  VERDICT: *** FAIL *** (first failing check: 6)
           REJECT this board, and write  1  on it.
           Nothing else needs writing - run.csv holds the rest.