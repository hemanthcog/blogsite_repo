Services did not become healthy. Check logs in C:\Users\Administrator\Downloads\Blogsite_application\logs
At C:\Users\Administrator\Downloads\Blogsite_application\start-local.ps1:96 char:1
+ throw "Services did not become healthy. Check logs in $logs"
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : OperationStopped: (Services did no...pplication\logs:String) [], RuntimeException     
    + FullyQualifiedErrorId : Services did not become healthy. Check logs in C:\Users\Administrator\Downloads\Blog  
   site_application\logs





foreach ($file in Get-ChildItem .\logs\*.log -ErrorAction SilentlyContinue) { Write-Output "`n--- $($file.Name) ---"; Get-Content -LiteralPath $file.FullName -Tail 80 }
Write-Output "`n--- Listening ports ---"
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue | Where-Object { $_.LocalPort -in 8080,8081,8082 } | Select-Object LocalAddress,LocalPort,OwningProcess
