## The set of commands to be enhanced

| #    | Test                         | Manual Review Result | Log Parser Result | Feedback                                                     |
| ---- | ---------------------------- | -------------------- | ----------------- | ------------------------------------------------------------ |
| 1    | Post-RackInventoryTest       | Fail                 | Fail              | Compare-WcsRackConfig-Error.log                              |
| 2    | Pre-RackInventoryTest        | Fail                 | Fail              | Compare-WcsRackConfig-Error.log                              |
| 3    | Pre-Verify-WcsDataIntegrity  | Fail                 | Fail              | VerifyTestResult49.log                                       |
| 4    | Post-Verify-WcsDataIntegrity | Fail                 | Fail              | VerifyTestResult49.log                                       |
| 5    | 1-BIOSUpdate                 | Fail                 | Fail              | Separate Cycles and include paths to cycle that caused FAIL  |
| 6    | Post-Check-WcsNvdimmError    | Fail                 | Fail              | CheckNvdimmSEL-summary.log reveals the actual Sel errors     |
| 7    | Pre-Verify-WcsPmemError      | Fail                 | Fail              | Add path to directory to see if any files regarding the error can be  found such as the Suspect Windows file |
| 8    | Post-Verify-WcsPmemError     | Fail                 | Fail              | Add path to directory to see if any files regarding the error can be  found such as the Suspect Windows file |
| 9    | Post_Check-SASError          | Fail                 | Fail              | Summary-GetSASHBAErrorCount.log                              |
| 10   | Pre_CorsicaStatus            | Fail                 | Fail              | Crash dump error                                             |
| 11   | Post_CorsicaStatus           | Fail                 | Fail              | Crash dump error                                             |

| Test # | Test                    | Manual Review Result | Log Parser Result | Feedback                                       |
| ------ | ----------------------- | -------------------- | ----------------- | ---------------------------------------------- |
| 1      | Pre-Check-WcsPmemError  | Fail                 | Fail              | Test-Transcript.log - Found 9 suspect error(s) |
| 2      | SS-CorsicaWLG           | Pass                 | Fail              | Test-Transcript.log                            |
| 3      | Post-Check-WcsPmemError | Fail                 | Fail              | Test-Transcript.log - Found 9 suspect error(s) |

```json

```



### Pre-RackInventoryTest

|  #   | File Path (Based on a file directory named Test-Pass-***) | Log File Name | Content of parsing | Logic of parsing |
| :--: | :-------------------------------------------------------: | :-----------: | :----------------: | :--------------: |
|  1   |                            ./                             |               |                    |                  |
|  2   |                                                           |               |                    |                  |
|  3   |                                                           |               |                    |                  |

### Post-RackInventoryTest

### Pre-Verify-WcsDataIntegrity

### Post-Verify-WcsDataIntegrity

### 1-BIOSUpdate

### Post-Check-WcsNvdimmError

### Pre-Verify-WcsPmemError

### Post-Verify-WcsPmemError

### Post_Check-SASError

### Pre_CorsicaStatus

### Post_CorsicaStatus



<h1>111</h1>

<table>
    <tr>
        <th rowspan="2">值班人员</th>
        <th>星期一</th>
        <th>星期二</th>
        <th>星期三</th>
    </tr>
    <tr>
        <td>李强</td>
        <td>张明</td>
        <td>王平</td>
    </tr>
</table>