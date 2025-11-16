# Polimaster PM1401GN infrared communication protocol

Revision 1 (16.11.2025)

## Overview
PM1401GN uses an infrared communication protocol (aka IrDA).

In order to connect to the device, the device is supposed to be connected via it's service name and it's address.

After that the host device sends special bytes (commands) to which the device responds with response codes and data.

## Commands and status codes

### Device response codes
Device responds to commands with a response code followed by an optional data section.

Example device response: `160 0 12 114 0 9 53 48 49 49 56 32`

First 6 bytes is the response code (`Ok1`): `160 0 12 114 0 9`

Followed by an optional data section: `53 48 49 49 56 32`

#### Table of response codes used by the device


| Code name | Bytes            |
|-----------|------------------|
|Ok         |`160 0 5 178`     |
|Ok1        |`160 0 12 114 0 9`|
|Ok2        |`160 0 8 242`     |
|Ok3        |`160 0 3`         |
|Ok4        |`160 0 8 114 0 5` |
|OkHistory  |`144 0 54 114 0`  |
|Err        |`192 0 3`         |


The last code (`Err`) is the error code if the device responded with it without any additional data the command have failed.

### Device commands

Host sends commands to the device. They are used to fetch history, change device settings and more.

#### Table of available commands, their names and response codes:

|Command name            | Bytes                        | Response Code |
|------------------------|------------------------------|---------------|
|GetDeviceID             |`131 0 5 177 1`               |Ok1            |
|GetTime                 |`131 0 5 177 213`             |Ok2            |
|SetTime                 |`130 0 10 177 213 242 0 0 0`  |Ok3            |
|GetHistory              |`131 0 5 177 64`              |OkHistory      |
|DelHistory              |`130 0 5 177 66`              |Ok3            |
|GetHistoryNext          |`131 0 3`                     |OkHistory      |
|GetGammaN               |`131 0 5 177 144`             |Ok4            |
|SetGammaN               |`130 0 10 177 144 114 0 5 0 0`|Ok3            |
|GetHistoryRecordInterval|`131 0 5 177 209`             |Ok4            |
|SetHistoryRecordInterval|`130 0 10 177 209 114 0 5 0 0`|Ok3            |
|GetBatteryVolts         |`131 0 5 177 207`             |Ok4            |
|GetBatteryThreshold     |`131 0 5 177 210`             |Ok4            |
|SetAddress              |`130 0 10 177 0 114 0 5 0 0`  |Ok3            |
|GetWord                 |`131 0 5 177 156`             |Ok4            |
|SetWord                 |`130 0 10 177 156 114 0 5 0 0`|Ok3            |
|GetCalibrationValue     |`131 0 5 177 201`             |Ok4            |

#### Commands overview
## GetDeviceID
```
>131 0 5 177 1
<160 0 12 114 0 9 53 48 49 49 56 32
```
Response code: `160 0 12 114 0 9` (`Ok1`)

Data section: `53 48 49 49 56 32`

Data section is decoded using ASCII characters back into a string that represents device's serial number.

Decoded serial number: `50118`

## GetTime
```
>131 0 5 177 213
<160 0 8 242 169 175 215 0
```
Response code: `160 0 8 242` (`Ok2`)

Data section: `169 175 215 0`

Data section represents device's internal date and time setting, it's decoded using a special function.

```C#
DateTime BytesToTime(byte x1, byte x2, byte x3)
{
    var int64LiValue = 630507456000000000 + ((long)x1 + 256 * x2 + 256 * 256 * x3) * 10000000 * 60 - 3 * 36000000000;
    return new DateTime(int64LiValue);
}
```

Where `x1`, `x2`, `x3` are 0th, 1st and 2nd bytes in the data section.

Last byte in the data section is an unknown value, it was possibly made to offer additional precision. Author is unsure.

Decoded time: `16.11.2025 2:49:00`

## SetTime

Example: setting date time to `16.11.2025 20:16:00`
```
>130 0 10 177 213 242 192 179 215
<160 0 3
```

Last 3 bytes in the command (`192 179 215`) are used to store the new date time value.

Following function is to generate these three bytes from date time:
```C#
byte[] TimeToByte(DateTime dt)
{
    long ticks = (dt.Ticks - 630507456000000000) / 60 / 10000000;
    byte x1 = (byte)ticks;
    byte x2 = (byte)(ticks >> 8);
    byte x3 = (byte)(ticks >> 16);
    return new[] { x3, x2, x1 };
}
```


## GetHistory

**When history reading operation has been started, device may not respond to any other commands**

```
>131 0 5 177 64
<144 0 54 114 0 51 131 147 215 0 12 0 70 0 141 147 215 0 13 0 70 0 151 147 215 0 14 0 70 0 161 147 215 0 14 0 70 0 171 147 215 0 13 0 70 0 181 147 215 0 13 0 70 0
```
Response code: `144 0 54 114 0` (`OkHistory`) 

Data section: `51 131 147 215 0 12 0 70 0 141 147 215 0 13 0 70 0 151 147 215 0 14 0 70 0 161 147 215 0 14 0 70 0 171 147 215 0 13 0 70 0 181 147 215 0 13 0 70 0`

Data section represents amount of bytes to read and a limited chunk of device's records. Next chunk of records could be read using `GetHistoryNext` command.

The following code is used to get an amount of bytes that are used to store the history records in this chunk
```C#
int CheckHistoryResult(IList<byte> buff)
{
    byte[] array = CommunicationCommands["OkHistory"];
    if (buff.Count < array.Length)
    {
        return -1;
    }
    for (int i = 1; i < array.Length; i++)
    {
        if (i != 2 && buff[i] != array[i])
        {
            return -1;
        }
    }
    if (buff[0] == 144 || buff[0] == 160)
    {
        return 256 * buff[4] + buff[5] - 3;
    }
    return -1;
}
```

## DelHistory
```
>130 0 5 177 66
<160 0 3
```

Response code: `160 0 3` (`Ok3`)

## GetHistoryNext

**When history reading operation has been started, device may not respond to any other commands**

```
>131 0 3
<144 0 54 114 0 51 191 147 215 0 13 0 70 0 201 147 215 0 13 0 70 0 211 147 215 0 13 0 70 0 221 147 215 0 13 0 70 0 231 147 215 0 13 0 70 0 241 147 215 0 12 0 70 0
```
Response code: `144 0 54 114 0` (`OkHistory`)

Data section: `51 191 147 215 0 13 0 70 0 201 147 215 0 13 0 70 0 211 147 215 0 13 0 70 0 221 147 215 0 13 0 70 0 231 147 215 0 13 0 70 0 241 147 215 0 12 0 70 0`

Data section is parsed the same way as in `GetHistory`


## GetGammaN
```
>131 0 5 177 144
<160 0 8 114 0 5 50 0
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `50 0`

Data section is parsed using the following function:
```C#
(data[0] | data[1] << 8) / 10.0
```
Where `data` is the data section

Decoded gamma N: `5`

## SetGammaN
Example: setting gamma N to `9.2`
```
>130 0 10 177 144 114 0 5 92 0
<160 0 3
```
Response code: `160 0 3` (`Ok3`) 

Bytes 8 and 9 (beginning from index 0) in the command are used to store the new N value

Byte 8 should be: `value * 10`

Byte 9 should be: `(value * 10) >> 8`

## GetHistoryRecordInterval
```
>131 0 5 177 209
<160 0 8 114 0 5 10 0
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `10 0`

Data section is parsed using the following function:
```C#
(data[0] | data[1] << 8)
```
Where `data` is the data section

Decoded history recording interval (`min`): `10`

## SetHistoryRecordInterval
Example: setting recording interval to `512`
```
>130 0 10 177 209 114 0 5 0 2
<160 0 3
```
Response code: `160 0 3` (`Ok3`)

Bytes 8 and 9 (beginning from index 0) in the command are used to store the new value

Byte 8 should be: `value`

Byte 9 should be: `value >> 8`

## GetBatteryVolts
**This value is available only after device measures the battery voltage, which happens only after some time after power up**
```
>131 0 5 177 207
<160 0 8 114 0 5 129 24
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `129 24`

Data section is parsed using the following function:
```C#
(data[0] + 256 * data[1]) * BatteryReadoutCoefficient / 4096.0
```
Where `BatteryReadoutCoefficient` is a calibration value... (`0.838` approx)

## GetBatteryThreshold
```
>131 0 5 177 210
<160 0 8 114 0 5 1 21
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `1 21`

Data section is parsed using the following function:
```C#
(data[0] + 256 * data[1]) * BatteryReadoutCoefficient / 4096.0
```
The result of this function should always be equal to `1.1`. Adjust `BatteryReadoutCoefficient` based on this value.

## SetAddress

This command is used to set an address in the EEPROM to work with.

This command should be called before calling `GetWord` or `SetWord` command to set the EEPROM's working address which should be read or edited.

Example: set working address to `954`
```
>130 0 10 177 0 114 0 5 186 3
<160 0 3
```
Response code: `160 0 3` (`Ok3`)

Bytes 8 and 9 (beginning from index 0) are used to store the address to set the pointer to

Byte 8 should be: `value`

Byte 9 should be: `value >> 8`

## GetWord
**Dont forget to set the working address by using the `SetAddress` command** 
```
>131 0 5 177 156
<160 0 8 114 0 5 215 0
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `215 0`

This command reads the byte at the working address and a byte after it.

If the working address was `954`, then the first byte (`215`) in the data section is the value stored at address `954` and the second byte (`0`) in the data section is the value stored at address `955`

## SetWord
**Dont forget to set the working address by using the `SetAddress` command**
```
>130 0 10 177 156 114 0 5 215 0
<160 0 3
```
Response code: `160 0 3` (`Ok3`)

Bytes 8 and 9 (beginning from index 0) in the command are used to store the new values for the byte at the working address and the byte at the address after it.

If the working address was `954`, the the byte at the address `954` would be set to `215` and the byte at address `955` would be set to `0`

## GetCalibrationValue
```
>131 0 5 177 201
<160 0 8 114 0 5 193 1
```
Response code: `160 0 8 114 0 5` (`Ok4`)

Data section: `193 1`

Data section is parsed using the following function:
```C#
(data[0] * 100.0 / 255.0) + (data[1] * 100)
```
Decoded calibration value (`cps/μSv/H`): `175,68627450980392`

## Reading other values from the memory

Not all the settings and info in the device could be retrieved using conventional function. Some values are only accessible by reading the EEPROM via commands.

## Neutron N

Neutron alarm N is stored in a single byte at address 81. Author was not able to completely understand in what format it is stored.

|N   | Value |
|----|-------|
|1.0 | 16    |
|1.1 | 18    |
|2.2 | 35    |
|3.3 | 53    |
|4.4 | 70    |
|5.0 | 80    |
|5.5 | 88    |
|6.6 | 106   |
|6.8 | 109   |
|7.7 | 123   |
|8.8 | 141   |
|9.0 | 144   |
|9.9 | 158   |

Author's attempt at creating functions to decode and encode it:
```C#
private static double GetNeutronCoeffFromByte(byte b)
{
    // format: i1.i2, eg 9.9; 8.8
    double i1 = (b & 240) >> 4; // First integer
    double i2 = (b & 15) / 16.0; // Second integer
    return Math.Round(i1 + i2, 1); // Can fluctuate a bit, +- 0.025 from the actual result, so we round it to make it just two digits
}

private static byte GetByteFromNeutronCoeff(double coeff)
{
    // -1 error at low coefficient
    int i1 = (int)Math.Truncate(coeff) << 4; // First integer
    int i2 = (int)((coeff - Math.Truncate(coeff)) * 16); // Second integer
    if (coeff <= 1.1) // temporary fix for -1 error 
    {
        i2 += 1;
    }
    return (byte)(i1 + i2);
}
```

## Auto calibration

Value is stored at address 11 in a binary representation of the value at 3th bit (beginning from index 0)

## Alarm change enable and coefficient change enable

Both flags are stored at the same byte in memory (at address 9)

Alarm change enable and coefficient change enable flags are stored at 6th and 5th bits in the binary representation of the value (beginning from index 0)

| Alarm change | Coefficient change | Byte value | Bit value     |
|--------------|--------------------|------------|---------------|
|0             |0                   |16          |00010**00**0   |
|1             |0                   |18          |00010**01**0   |
|0             |1                   |20          |00010**10**0   |
|1             |1                   |22          |00010**11**0   |

## Audio and vibro alarms

Both flags are stored at the same byte in memory (at address 10)

Vibro and audio alarm flags are stored at at 6th and 7th bits in the binary representation of the value (beginning from index 0)

| Audio | Vibro | Byte value | Bit value   |
|-------|-------|------------|-------------|
|0      |0      |32          |001000**00** |
|1      |0      |33          |001000**01** |
|0      |1      |34          |001000**10** |
|1      |1      |35          |001000**11** |

## Calibration value

Calibration value is stored at 14th and 15th memory addresses.

Format used is the same format as when reading the value.

Byte at address 14 should be: `(byte)((value % 100.0) / (100.0 / 255.0))`

Byte at address 15 should be: `(byte)(value / 100)`

## Parsing history records

Each history record is exactly 8 bytes long.

Record example:
```
251
196
213
0 
13
0
70
0
```
Where:

| Index | Value | Meaning         |
|-------|-------|-----------------|
|0      |251    |Date time byte 1 |
|1      |196    |Date time byte 2 |
|2      |213    |Date time byte 3 |
|3      |0      | -               |
|4      |13     |Gamma cps byte 1 |
|5      |0      |Gamma cps byte 2 |
|6      |70     |Event type       |
|7      |0      |Neutron cps byte |

Date time is always at bytes 0 - 2, date time is parsed using the same function as in `GetTime` command.

Event type is always at index 6.

Event types table:
| Value | Meaning                            |
|-------|------------------------------------|
|49     |Device turned on                    |
|48     |Device turned off                   |
|67     |Calibration done in cps mode        |
|99     |Calibration done in dose rate mode  |
|70     |Background record in cps mode       |
|102    |Background record in dose rate mode |
|83     |Gamma N changed                     |
|65     |Gamma alarm in cps mode             |
|97     |Gamma alarm in dose rate mode       |
|78     |Neutron alarm                       |
|115    |Alarm modes changed                 |

**Alarm neutron in CPS/dose rate mode missing?**

### Device turned on
No values to parse.
### Device turned off
No values to parse.

### Gamma alarm in cps mode/Background record in cps mode/Calibration done in cps mode/Alarm neutron

Gamma cps function (indexes 5 and 4):
```C#
(ushort)(array[5] << 8 | array[4])
```

Neutron cps function (index 7):
```C#
array[7]
```

**Only for calibration done in cps mode: divide function result by 2**

**Author is not sure if the neutron cps value should be divided by 2 aswell**

### Gamma N changed

Old gamma N function (index 5):
```C#
array[5] / 10.0
```

New gamma N function (index 4):
```C#
array[4] / 10.0
```

### Alarm modes change

Old alarm status function (index 5):
```C#
array[5]
```

New alarm status function (index 4):
```C#
array[4]
```

Both statuses are stored in the same format as described in the section on audio and vibro alarms

### Gamma alarm in dose rate mode/Calibration done in dose rate mode

Gamma dose rate function (indexes 5 and 4) (in μSv/H):
```C#
(ushort)(array[5] << 8 | array[4]) / 100.0
```

Neutron cps function (index 7):
```C#
array[7]
```
