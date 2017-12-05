```powershell
Get-Content .\access.log |
% {New-Object PSObject -Property @{
  Ip = $_.Split(" ")[0];
  Path = $_.Split('"')[1];
  Referer = $_.Split('"')[3];
  UserAgent = $_.Split('"')[5];
  Time = ([regex]("\[(.*)\]")).matches($_)[0].groups[1].value;
  AppId = ([regex]("(\w+)\s\.$")).matches($_)[0].groups[1].value}
} |
#uncomment for appid filtering
#? { $_.AppId -eq "r6db"} |
select -First 5


```