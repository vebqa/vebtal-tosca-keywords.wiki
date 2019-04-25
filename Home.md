# Special Execution Tasks

### VEBTAL

| Name | Attributes | Description |
|------|------------|-------------|
| StartVebtal | **Arguments**: <br> **Directory**: <br> **Path**: <br> **ExitCode**: <br> **StandardOutputFile**: <br> **TimeoutForExit**: <br> **WaitForExit**: |  |

### Selenese

| Name | Attributes | Description |
|------|------------|-------------|
| SeleneseExecute | **Command**: <br> **Target**: <br> **Value**: |  |

### PDF

| Name | Attributes | Description |
|------|------------|-------------|
| PDFExecute | **Command**: <br> **Target**: <br> **Value**: |  |

### TN3270

| Name | Attributes | Description |
|------|------------|-------------|
| TN3270Execute | **Command**: <br> **Target**: <br> **Value**: |  |

### TN5250

| Name | Attributes | Description |
|------|------------|-------------|
| TNExecute | **Command**: <br> **Target**: <br> **Value**: |  |

### Image Compare

| Name | Attributes | Description |
|------|------------|-------------|
| ICompExecute | **Command**: <br> **Target**: <br> **Value**: |  |

### Msg-Outlook

| Name | Attributes | Description |
|------|------------|-------------|
| MSGExecute | **Command**: <br> **Target**: <br> **Value**: |  |

### Test Data

| Name | Attributes | Description |
|------|------------|-------------|
| TNTestData | **Command**: <br> **Target**: <br> **Value**: |  |

### File Management

| Name | Attributes | Description |
|------|------------|-------------|
| WaitForFile | **File**: path to File <br> **TimeOut**: ms to wait for file <br> **Interval**: ms | wait for a file to appear |
| IdentifyFileWithPattern | **Path**: Folder path to File <br> **Pattern**: This parameter can contain a combination of valid literal path and wildcard (* and ?) characters <br> **Buffer**: Buffer Name | Save the file name(with path) which matches the given pattern in buffer |
| ClearDirectory | **Directory**: Path to the directory | Delete all files in a directory |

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
| DeleteBuffer |  | Deletes all values assigned in buffer |

### WireMock

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMessage | **Host**: <br> **API**: <br> **Message**: |  |
| ResetSession | **Host**: |  |

### GreenMail

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMail | **host**: <br> **port**: <br> **user**: <br> **password**: <br> **expectedSubject**: <br> **expectedBody**: |  |
| CountMails | **host**: <br> **port**: <br> **user**: <br> **password**: |  |
| DeleteAllMessages | **host**: <br> **port**: <br> **user**: <br> **password**: |  |
| ListMails | **host**: <br> **port**: <br> **user**: <br> **password**: |  |
| SendMail | **relay**: <br> **to**: <br> **from**: <br> **subject**: <br> **body**: |  |

### Logging

| Name | Attributes | Description |
|------|------------|-------------|
| LogValue | **Value**: |  |

### Miscellaneous

| Name | Attributes | Description |
|------|------------|-------------|
| StartJava | **Arguments**: <br> **Directory**: <br> **Path**: <br> **ExitCode**: <br> **StandardOutputFile**: <br> **TimeoutForExit**: <br> **WaitForExit**: |  |
