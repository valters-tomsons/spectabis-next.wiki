# Prerequisites
**`SpectabisNext`:**
- `.NET Core 3.1 SDK & Runtime`
 
**`SpectabisService`:**
- `.NET Core 3.0 SDK & Runtime`
- [`azure-functions-core-tools`](https://www.npmjs.com/package/azure-functions-core-tools)

# Locally Testing API Service
**Hello World:**
- Make sure you have installed prerequisites
- go to `src/SpectabisService/`
- run `func host start --dotnet`
- take note of Url if it runs

**Updating service client with local url:**
- Open `ServiceClient.Services.SpectabisClient`
- Target `ServiceBaseUrl` to your localpath url

You can ignore errors from `ServiceCredentialsHelper` about not finding API key. They are not required when running api functions locally.
