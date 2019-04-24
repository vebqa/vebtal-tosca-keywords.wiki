# Special Execution Tasks

### VEBTAL

| Name | Attributes | Description |
|------|------------|-------------|
| StartVebtal |||

### Selenese

| Name | Attributes | Description |
|------|------------|-------------|
| SeleneseExecute | **Command**: ,<br> **Target**: ,<br> **Value**: |  |

### PDF

| Name | Attributes | Description |
|------|------------|-------------|
| PDFExecute | **Command**: , **Target**: , **Value**: |  |

### TN3270

| Name | Attributes | Description |
|------|------------|-------------|
| TN3270Execute | **Command**: , **Target**: , **Value**: |  |

### TN5250

| Name | Attributes | Description |
|------|------------|-------------|
| TNExecute | **Command**: , **Target**: , **Value**: |  |

### Image Compare

| Name | Attributes | Description |
|------|------------|-------------|
| ICompExecute | **Command**: , **Target**: , **Value**: |  |

### Msg-Outlook

| Name | Attributes | Description |
|------|------------|-------------|
| MSGExecute | **Command**: , **Target**: , **Value**: |  |

### Test Data

| Name | Attributes | Description |
|------|------------|-------------|
| TNTestData | **Command**: , **Target**: , **Value**: |  |

### File Management

| Name | Attributes | Description |
|------|------------|-------------|
| WaitForFile | **File**: path to File, **TimeOut**: ms to wait for file, **Interval**: ms | wait for a file to appear |
| IdentifyFileWithPattern | **Path**: Folder path to File, **Pattern**: This parameter can contain a combination of valid literal path and wildcard (* and ?) characters, **Buffer**: Buffer Name | Save the file name(with path) which matches the given pattern in buffer |
| ClearDirectory |||

### Test Data Service

| Name | Attributes | Description |
|------|------------|-------------|
| CreateRepository | **EndPoint**: , **Description**: , **Repository**: |  |
| DeleteRepository | **EndPoint**: , **Repository**: |  |

### Buffer Management

| Name | Attributes | Description |
|------|------------|-------------|
| EncodeFileToBuffer |||
| DecodeDataToFile |||
| DeleteBuffer |||

### WireMock

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMessage |||
| ResetSession |||

### GreenMail

| Name | Attributes | Description |
|------|------------|-------------|
| CheckMail |||
| CountMails |||
| DeleteAllMessages |||
| ListMails |||
| SendMail |||

### Logging

| Name | Attributes | Description |
|------|------------|-------------|
| LogValue | **Value**: |  |

### Miscellaneous

| Name | Attributes | Description |
|------|------------|-------------|
| StartJava |||