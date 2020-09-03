# LOGGER.class.ps1

## Dot Source

Import that class with dot sourcing... (example with file stored in C:\scripts)

```powershell
. 'C:\scripts\LOGGER.class.ps1'
```

## How to use

```powershell
# Write a log with levels
$logger = [LOGGER]::New().setDaily().setLevel([LEVEL]::INFORMATIONAL).setMessage('TEST message').Write();
```

This command outputs this line:

```
[2020/09/04 1:34:11][INFORMATIONAL] TEST message
```

```powershell
# Write a log with tags
$logger = [LOGGER]::New().setDaily();

$logger.addItem('wait_time', 50);
$logger.addItem('device', 'blackbox');
$logger.addItem('ip_address', '192.168.10.254')
$logger.addItem('user', 'acamposm')

#finally
$logger.Write();
```

### OR 
```powershell
# You can write it as single statement...
$logger = [LOGGER]::New().
    setDaily().
    addItem('wait_time', 50).
    addItem('device', 'blackbox').
    addItem('ip_address', '192.168.10.254').
    addItem('user', 'acamposm').
    Write();
```

This command outputs this line of log:

```
[2020/09/04 1:39:59] wait_time="50"; device="blackbox"; ip_address="192.168.10.254"; user="acamposm"
```
