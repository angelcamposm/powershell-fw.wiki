
```powershell
. 'C:\Users\acampos\Desktop\CHRONO.class.ps1';

$chrono = [CHRONO]::New().ChronoStart();


Start-Sleep -Seconds 2


$chrono.ChronoStop().Results();
```

results
```
$chrono.ChronoStop().Results();


Days              : 0
Hours             : 0
Minutes           : 0
Seconds           : 2
Milliseconds      : 0
Ticks             : 20009917
TotalDays         : 2,31596261574074E-05
TotalHours        : 0,000555831027777778
TotalMinutes      : 0,0333498616666667
TotalSeconds      : 2,0009917
TotalMilliseconds : 2000,9917
```