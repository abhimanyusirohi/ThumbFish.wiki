ThumbFish works using two modules, ThumbFish.dll (COM SelfReg) and Provider.dll (Win32 DLL).

## ThumbFish.dll 
1. Implements all the Windows Explorer Shell Extension Handlers: Context-Menu, Preview, Thumbnail and Windows Search handlers. 
2. Contains all the user-interface items (Dialogs, Menus).
3. Implemented as a Self Registering COM DLL. Registers the Shell Extension handlers for supported file extensions such as .mol, .rxn etc.

This main module is also responsible for loading the Chemistry brain of ThumbFish which is the **provider** library. When ThumbFish loads, it tries to find a DLL with the name **provider.dll** in its installation directory. It loads the provider library if it finds one and saves the address of API functions. It also initialises the log file in user's AppData directory.

## Provider.dll
The provider is the chemical brain of ThumbFish that provides API functions to render structures, calculate chemical properties, perform conversion from one format to other and more. The main module (ThumbFish.dll) loads provider.dll. It then looks for the Execute API function and saves the function address. This function is declared in [Types.h] as:

`LPOUTBUFFER Execute(LPCOMMANDPARAMS command, LPOPTIONS options);`

Types.h (https://github.com/abhimanyusirohi/ThumbFish/blob/master/TFShellExt/Types.h) is shared between the main module and provider. 

The default provider is implemented using [Indigo Chemistry Toolkit](http://ggasoftware.com/opensource/indigo). Users can implement their own providers by creating a simple Win32 DLL project, adding Types.h (and other related headers) and implementing and exporting the above **Execute** API function. If the new provider.dll is placed alongside main module (ThumbFish.dll), then  custom provider implementation will be used for all chemical operations. This way users can fully control how their structures are rendered and can avoid using the default third-party provider. 

The [GitHub Task #75](https://github.com/abhimanyusirohi/ThumbFish/issues/75) is created to make changes to the installer that will allow a user to skip installation of the default provider. This would allow users to install ThumbFish without installing the default provider. Users can then install their own provider in ThumbFish installation directory.