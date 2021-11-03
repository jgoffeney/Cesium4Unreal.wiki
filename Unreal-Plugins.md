[[Back|Unreal Topics]]

## Troubleshooting

### Loading Error

![LoadError](https://user-images.githubusercontent.com/10659547/140069855-e6dbdb11-5ba4-4142-96b1-06bd37d0fea8.png)

When loading the Unreal project sometimes the error occurs with the text:

```There may be an operating system error, the module may not be properly set up, or a plugin which has been included into the build has not been turned on.```

To find the actual problem go to your project directory and go into _Saved/Logs_ and open the most recent log file.  My error indicates a DLL is missing 
and then follows with each directory where the loader is looking for it.
```
LogWindows: Failed to load 'C:/Users/Jason Goffeney/OneDrive/Documents/Unreal Projects/GdalPluginTest/GdalBlank2/Binaries/Win64/UE4Editor-GdalBlank2.dll' (GetLastError=126)
LogWindows:   Missing import: gdal303.dll
```
## Third Party


 