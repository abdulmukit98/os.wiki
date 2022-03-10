Below code create PowerShell profile in documents

`
new-item -path $profile -type file -force
`

This code manage administer permission. Run windows terminal as adminstrator then

`
Set-ExecutionPolicy RemoteSigned
` 

PowerShell Function type
```
cd e:
function cdd{
	cd 'e:\'
}
function cdf{
	cd 'f:\'
}
function edge{
	& 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
}
function sublime_text{
	& 'E:\Program Files x86\Sublime Text 3\sublime_text.exe'
}
```
