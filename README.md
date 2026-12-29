# Advanced Physics Laboratory II | Experimental data

This collection brings together my measurements from radiation counting, oscilloscope experiments, and slit measurements with a lock-in amplifier. It preserves instrument exports and working tables.

## Start with radioactive decay

The [half-life series](Radioactivity%20Lab/half%20life%20data.tsv) contains 30 consecutive 30-second counts at 880 V. Counts fall from 2,318 to 91. A useful question is how the estimated half-life changes when background counts are included in the model.

| Measurement | What to look for |
| --- | --- |
| [Background](Radioactivity%20Lab/Background%20Radiation.tsv) and [cobalt](Radioactivity%20Lab/Cobalt.tsv) | Compare counting fluctuations after accounting for different acquisition times. |
| [Voltage scan](Radioactivity%20Lab/JG%20Voltage%20Test.tsv) | Examine the detector response as voltage changes. |
| [Experiment 3 background](Radioactivity%20Lab/Exp%203%20background.tsv) | One 30-second count appears below a header reporting zero runs. Verify the run before using it for subtraction. |

The TSV files begin with instrument settings. Use the acquisition timestamps for elapsed time between measurements and the counting duration for exposure.

## Oscilloscope and optics

- [Copper](JG_Lab2_Copper.csv) and [aluminum](Lab2%20Julian_1_alum.csv) contain paired hammer and piezoelectric signals. Check the channel time bases before comparing delays.
- [Original scope export](F0000MTH.CSV) and [two-column table](ADV%20Lab%202%20Data%20Simple.csv) contain the same 1,024 signal pairs. The export retains instrument settings.
- [Slit experiment](Lab%205_Lockin/Slit%20Exp%20Data.csv) records voltage against displacement from the center, alongside setup parameters.
