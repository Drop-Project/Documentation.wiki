Now there is only one step remaining: Sending the accepted files to the server. The files are sent one by one. Each file transmission is initialized with one package only containing the id of the next file.
```
[2 BYTES] File ID                   // ID of the next sending file (16 bit)
```