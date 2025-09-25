We want to use the slope of linear regression on close over 89 period to determine  the trend.
_len = 89
lr(_len) => ta.linreg(close, _len, 0)

When slope is negative we look shorts and when slope is positive, we look for longs.

---
Visuals:
1. Keltner Channel (50,2) - all lines in gray, 50 ema in orange.
2. Location profile of 60 min. Attached is the code in location profile.txt
Colors are also given in the file.

---
Trades and Short codes:
There will two trades long and short. Long trades should be short coded in small case e1 and short trades s1. 

Profits are booked every 4 x atr from the entry price and short coded pe1 and ps1. 

Exits or Stops for longs (xe1)
When there is lower low below VAL.

Exits or Stops for shorts (xs1)
When there is higher high above VAH.

---
Entry criteria for e1
1. Slope of LR > 0
2. Angle of LR > 25 degrees
3. LP moves higher which means the VAH > VAH[1]
4. Enter when price comes to VAH, POC or VAL. When price comes to any of these, we can trigger entries.

--
Entry criteria for s1
1. Slope of LR <0
2. Angle of LR < -25 degrees
3. LP moves lower which means the VAH < VAH[1]
4. Enter when price comes to VAH, POC or VAL. When price comes to any of these, we can trigger entries.


 
