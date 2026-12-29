winget install --id EclipseAdoptium.Temurin.17.JDK --exact
winget install --id Apache.Maven --exact

java -version
mvn -version

Set-Location "C:\Users\2505163\OneDrive - Cognizant\Desktop\Blogsite_application"
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\start-local.ps1

Then open http://localhost:8080. Stop the services with:
.\stop-local.ps1
