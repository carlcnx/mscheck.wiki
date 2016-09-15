Scan Metastock database and report following type of errors:
- Invalid relation between Open, Low, High and Close prices
- Abnormal loss or gain on Close price
- Invalid format on database fields
- Missing .dat file

Requires Python 2.7

Run from command promt. This example on Windows writes report in
file check.txt:

  python -m mscheck "C:/MSDATA" > check.txt