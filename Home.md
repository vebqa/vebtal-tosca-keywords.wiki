# Special Execution Tasks

### VEBTAL

| Name | Attributes | Description |
|------|------------|-------------|
| StartVebtal | **Arguments**: <br> **Directory**: <br> **Path**: <br> **ExitCode**: <br> **StandardOutputFile**: <br> **TimeoutForExit**: <br> **WaitForExit**: |  |

### Selenese

| Name | Attributes | Description |
|------|------------|-------------|
| SeleneseExecute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vmi/selenese-runner-java/blob/master/docs/supported-command-list.txt |

### PDF

| Name | Attributes | Description |
|------|------------|-------------|
| PDFExecute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-pdf/wiki/Commands |

### TN3270

| Name | Attributes | Description |
|------|------------|-------------|
| TN3270Execute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-3270/wiki/Commands |

### TN5250

| Name | Attributes | Description |
|------|------------|-------------|
| TNExecute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-5250/wiki/Commands |

### Image Compare

| Name | Attributes | Description |
|------|------------|-------------|
| ICompExecute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-imagecompare/wiki/Commands |

### Msg-Outlook

| Name | Attributes | Description |
|------|------------|-------------|
| MSGExecute | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-msg/wiki/Commands |

### Test Data

| Name | Attributes | Description |
|------|------------|-------------|
| TNTestData | **Command** <br> **Target** <br> **Value** | Please refer to https://github.com/vebqa/vebtal-testdata/wiki/Command |

### File Management

| Name | Attributes | Description |
|------|------------|-------------|
| WaitForFile | **File**: Path to File <br> **TimeOut**: ms to wait for file <br> **Interval**: ms | Wait for a file to appear |
| IdentifyFileWithPattern | **Path**: Folder path to File <br> **Pattern**: This parameter can contain a combination of valid literal path and wildcard (* and ?) characters <br> **Buffer**: Buffer Name | Save the file name(with path) which matches the given pattern in buffer |
| ClearDirectory | **Directory**: Path to the directory | Delete all files in a directory |

### Flat File

| Name | Attributes | Description |
|------|------------|-------------|
| GetColumnNames | **FilePath**: Path to File <br> **RowNumber**: Row with column names | Gets the list of column names from given row |
| GetColumnValue | **FilePath**: Path to File <br> **RefColName**: Column name for the text to find <br> **TextInRefCol**: Text to find in reference column <br> **ResColName**: Resulting column name | Searches for a text in the reference column and gets the corresponding value from the resulting column |

### Test Data Service

| Name | Attributes | Description |
|------|------------|-------------|
| CreateRepository | **EndPoint**: Test Data Service URL <br> **Description**: Short description for the Repository <br> **Repository**: Name of Repository | Create a new repository |
| DeleteRepository | **EndPoint**: Test Data Service URL <br> **Repository**: Name of Repository | Delete a Repository |

### Buffer Management

| Name | Attributes | Description |
|------|------------|-------------|
| EncodeFileToBuffer | **InputFile**: Path to input file <br> **BufferParamName**: Buffer name | Convert any file to a string with Base64 encoding and save to buffer |
| DecodeDataToFile | **Payload**: Source of encoded file <br> **TargetFile**: path to save decoded file | Convert and save the Base64 encoded string to a corresponding file format |
| DeleteBuffer | - | Deletes all values assigned in buffer |

### WireMock

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMessage | **Host**: Host/domain name <br> **API**: <br> **Message**: |  |
| ResetSession | **Host**: Host/domain name |  |

### GreenMail

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMail | **host**: Host/Domain name <br> **port**: Port number <br> **user**: User name/ID <br> **password**: Password <br> **expectedSubject**: expected mail subject <br> **expectedBody**: expected body in mail | Verify the Subject and Body of a specific mail |
| CountMails | **host**: Host/Domain name <br> **port**: Port number <br> **user**: User name/ID <br> **password**: Password | Count number of mails in mailbox |
| DeleteAllMessages | **host**: Host/Domain name <br> **port**: Port number <br> **user**: User name/ID <br> **password**: Password | Delete all mails in mailbox |
| ListMails | **host**: Host/Domain name <br> **port**: Port number <br> **user**: User name/ID <br> **password**: Password | List all mails in mailbox |
| SendMail | **relay**: SMTP Relay service <br> **to**: receiver address <br> **from**: sender address <br> **subject**: email subject <br> **body**: email content/body | Send a mail |

### Logging

| Name | Attributes | Description |
|------|------------|-------------|
| LogValue | **Value**: Buffer name | Display buffer value |

### Business related tasks

| Name | Attributes | Description |
|------|------------|-------------|
| CheckWorkingDays | **StartDate**: Start date <br> **EndDate**: End date <br> **ExpectedDays**: Expected no. of working days between the given dates <br> **ExpectedMaxDays**: Expected no. of working days which may be greater than or equal to the actual | Calculates the no. of working days between the start & end dates, excluding saturdays, sundays, local holidays & no batch days. Either 'ExpectedDays' or 'ExpectedMaxDays' must be provided. For now, this works only for 2019. |

### Others

| Name | Attributes | Description |
|------|------------|-------------|
| StartJava | **Arguments**: <br> **Directory**: <br> **Path**: <br> **ExitCode**: <br> **StandardOutputFile**: <br> **TimeoutForExit**: <br> **WaitForExit**: |  |
