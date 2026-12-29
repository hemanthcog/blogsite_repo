winget install --id EclipseAdoptium.Temurin.17.JDK --exact
winget install --id Apache.Maven --exact

java -version
mvn -version

Set-Location "C:\Users\2505163\OneDrive - Cognizant\Desktop\Blogsite_application"
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\start-local.ps1


PS C:\Users\Administrator\Downloads\Blogsite_application> .\start-local.ps1
WARNING: A Java agent has been loaded dynamically (C:\Users\Administrator\.m2\repository\net\bytebuddy\byte-buddy-agent\1.14.19\byte-buddy-agent-1.14.19.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning    
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information   
WARNING: Dynamic loading of agents will be disallowed by default in a future release
Java HotSpot(TM) 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (C:\Users\Administrator\.m2\repository\net\bytebuddy\byte-buddy-agent\1.14.19\byte-buddy-agent-1.14.19.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning    
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information   
WARNING: Dynamic loading of agents will be disallowed by default in a future release
Java HotSpot(TM) 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
Dec 29, 2026 11:48:28 PM org.apache.http.client.protocol.ResponseProcessCookies processCookies
WARNING: Invalid cookie header: "set-cookie: __cf_bm=uXzddsyjbOqroTwT7Aeawr4oSOshXMZCU667Y_4mAF0-1798568308.698804-1.0.1.1-eDScVlE8DGNzkCsO82JAldocCoJkaj3zwKw74LzCC_76_Zq05nbWWunKjPsNobAzhupwDm75522XcS4YmQAQf7OdJkiaUvV.FJppRZEmkVPdtm29JDfylnuGtgSoz28_; HttpOnly; SameSite=None; Partitioned; Secure; Path=/; Domain=npmjs.org; Expires=Tue, 29 Dec 2026 18:48:28 GMT". Invalid 'expires' attribute: Tue, 29 Dec 2026 18:48:28 GMT


Then open http://localhost:8080. Stop the services with:
.\stop-local.ps1
