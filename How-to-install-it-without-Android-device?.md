## Simple answer

You can't, libraries I use only runs on ARM. But!  
You can run virtualisation of Android. Here's my recommendation of doing this

### 1. Install Android on virtualisation software like ESXi

First download Android 9 x86 from [here](https://osdn.net/projects/android-x86/releases/71931)  
Remember you have to download `android-x86_64-9.0-r2.iso` other images won't work because we'll be using `houdini` lib  
Next install Android using this [guide](https://www.nakivo.com/blog/installing-android-on-vmware-esxi-a-how-to-guide/)

### 2. Turn on NativeBridge

After successful installation of Android go to 'Settings' then 'Android-x86 options' and enable NativeBridge.

If it can't enable download houdini lib from [here](http://dl.android-x86.org/houdini/9_y/houdini.sfs) on your Android virtualisation.  
Then start Terminal Emulator app and run this
```
su
cd /sdcard/Download
mkdir /sdcard/arm
cp houdini9_y.sfs /sdcard/arm
setprop persist.sys.nativebridge 1
exit
```
After that go back to 'Android-x86 options' and enable NativeBridge

I strongly recommend to disable turning off screen in Developer Settings (refer to [this](https://wccftech.com/how-to-enable-android-9-0-pie-developer-options-tutorial/))

### 3. Install HaierACBridge

It should work now!