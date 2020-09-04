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

## Methods

* [addItem](#addItemitem-value)
* [setChannel](#setChannelchannel)
* [setDaily](#setDaily)
* [setLevel](#setLevellevel)
* [setMessage](#setMessagemessage)
* [setPath](#setPathpath)
* [setSeparator](#setSeparatorseparator)
* [outHost](#outHost)
* [outString](#toString)
* [Write](#Write)

#### .addItem($item, $value)

This method is used to add a series of elements to the Log record. It can be used to add more information than a message...

```powershell

$logger = [LOGGER]::New().
              addItem('date', '2020-09-04').
              addItem('hour', '12:07').
              addItem('device', 'blackbox').
              addItem('user', 'acamposm')

```

#### .setChannel($channel)

This method allow us to specify a Channel for the Log File, in other words, this method chages the name of the Log File.

```powershell

$logger = [LOGGER]::New().setChannel('requests')

```

#### .setDaily()

If you set this modifier, the log file will be stored as a daily log file (example: log_20200904.log)

```powershell

$logger = [LOGGER]::New().setDaily()

```

#### .setLevel($level)

With this modifier, you can add to the log line, a detailed information about the level or severity of the log.

```powershell

$logger = [LOGGER]::New().setLevel([Level]::INFORMATIONAL)

```

#### .setMessage($message)

This method allow us to add a log message to a log file. Only one message can be set, to add many, use .addItem() method.

```powershell

$logger = [LOGGER]::New().setMessage('Test message')

```

#### .setPath($path)

This method allow us to specify in wich folder the log file will be stored.

```powershell

$logger = [LOGGER]::New().setPath('C:\myScriptsDirectory\myLogsDirectory')

```
  
#### .setSeparator($separator)

This method allow us to specify what separator must be used to separate each log item, by default semicolon is used.

```powershell

$logger = [LOGGER]::New().setSeparator('|')

```

#### .outHost()

This method is an output method, allow us to print a screen message while the script is running.

```powershell

$logger = [LOGGER]::New().setMessage('Output message').outHost()

```

#### .outString()

This method is an output method, it returns an string with the current log message.

```powershell

$logger = [LOGGER]::New().setMessage('Output message').outString()

``` 

#### .Write()

This method is an output method, it writes the current Log to the Log File.

```powershell

$logger = [LOGGER]::New().setMessage('Output message').Write()

```