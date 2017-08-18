## Before you begin
* Ensure you are connected to internet as most of the packages, SDKs will get downloaded over the internet during installation itself.
* Ensure you have sufficient RAM available (if you plan to use emulator which can range from 512 Mb to 2048 Mb in size), we recommend at-least 8 Gb RAM but 4 Gb RAM should work fine.
* You'll need to sign in using your Microsoft email id (you@outlook.com or you@hotmail.com etc, optionally you may use your organisation account which is configured as Office365 account), sign up for a free Microsoft email here: [https://outlook.live.com/owa/](https://outlook.live.com/owa/)
* You'll need to sign up for Xamarin account as well to continue using Xamarin services, create your's for free here: [https://www.xamarin.com/account/register](https://www.xamarin.com/account/register)


### System requirements

**Windows**

For better experience, we recommend you to follow the official installation guide here: [https://developer.xamarin.com/guides/android/getting_started/installation/windows/](https://developer.xamarin.com/guides/android/getting_started/installation/windows/)

* Windows 10 with latest updates (Download your copy [here](https://www.microsoft.com/en-in/software-download/windows10ISO))
* Visual Studio 2017 with latest updates (Download your copy of [Community edition here](https://www.visualstudio.com/downloads/))
* Xamarin SDK (Xamarin SDK, Xamarin.Android SDK and Xamarin.iOS SDK)
* Android SDK

> When installing your copy of Visual Studio, select **Mobile development with .NET** under **Mobile & Games** section under **Workloads** tab of the installer.

> If you have Visual Studio 2017 already installed, go to **Control Panel** and select **Microsoft Visual Studio 2017** from the list, there after select **Change** button (_in the top_) to start the installer wizard, once the installer starts, select **Mobile development with .NET** under **Mobile & Games** section under **Workloads** tab of the installer.

_Before your proceed to install_

> Select **Individual components** tab, scroll to **SDKs, libraries and frameworks** section, ensure you select appropriate Android SDKs, Java JDK, Windows 10 SDK and then proceed with installation

_Important note to build and run iOS apps using Visual Studio on Windows_

* Even though you are using Xamarin to able to to build and ship apps on iOS, you will still need a compatible MacOS based laptop or pc to be able to build and run the app.
* On the compatible MacOS based laptop or pc you will need to install XCode (IDE to build iOS apps) 

**MacOS**

For better experience, we recommend you to follow the official installation guide here: [https://docs.microsoft.com/en-us/visualstudio/mac/installation](https://docs.microsoft.com/en-us/visualstudio/mac/installation)

* Mac OS Sierra with latest updates
* XCode with second latest version (v9 being latest at time or writing this wiki) (XCode can be downloaded either via **Apple developer portal** or via the **AppStore app** on your Mac), _if you have XCode already installed, we recommend to update to latest version, however for variety of reasons, you may not want to update your XCode, in that case try to build the solution, if you encounter errors while trying to build the solution, you may need to update your XCode to continue._
* Visual Studio for Mac with latest updates (Download your copy [here](https://www.visualstudio.com/downloads/))
* Xamarin SDK (Xamarin SDK, Xamarin.Android SDK and Xamarin.iOS SDK)
* Android SDK

> When installing Visual Studio for Mac, leave the options to default, the installer will install required (or missing) SDKs for Xamarin along with Visual Studio

Once done with setup of the environment, build and run the solution, create an issue in case you may face a challenge to run the app