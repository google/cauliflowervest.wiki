# Introduction

` csfde ` is the underlying tool that the GUI client makes use of to enable FileVault 2 on OS X 10.7 Lion. It is written in Objective-C++.

On OS X 10.8 Mountain Lion,  ` csfde ` is replaced with an Apple provided binary, ` fdesetup `.

If you wish to understand how ` csfde ` works or re-use it for your own automation reasons, this page will provide you additional information.

The ` csfde ` project is found in ` src/csfde `. The top level Makefile already includes rules to build the binary, however if you wish to build it yourself the typical ` xcodebuild ` step is appropriate.

# Usage

With no arguments ` csfde ` will provide basic usage information.

```
$ ./csfde
usage: csfde <disk_bsd_name> <username> <password>
```

An undocumented feature is that if the password argument is supplied value "-", then the real password will be expected on stdin to ` csfde `. Note that this feature is meant only to be used with scripts that write the password directly into stdin. It is not secure for direct interaction with a user because no tty modifications are made to not echo the password to the screen. The point of this feature is only to avoid having passwords visible on process list tables while ` csfde ` runs.

# In Normal Operation

` csfde ` is normally invoked by the Cauliflower Vest GUI client with the BSD disk name, username and password which should be used to authenticate against the OS and initiate disk encryption. The username and password must have already been used to login to the machine at some point.

For example, if your ` / ` mount is from disk ` /dev/disk1 `, then the GUI client will execute the following:

` csfde /dev/disk1 username - `

and then supply the password obtained from the user on stdin to ` csfde `.

# Output

` csfde ` returns exit status >0 and writes to stderr if an error occurred prior to completion of FileVault 2 setup.

Upon success, ` csfde ` will return exit status 0 and output a plist to stdout. The plist format is:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
       <key>LVGUUID</key>
       <string>AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAAAAAA</string>
       <key>LVUUID</key>
       <string>BBBBBBBB-BBBB-BBBB-BBBB-CCCCCCCCCCCC</string>
       <key>PVUUID</key>
       <string>DDDDDDDD-DDDD-DDDD-DDDD-EEEEEEEEEEEE</string>
       <key>error</key>
       <false/>
       <key>recovery_password</key>
       <string>ABCD-EFGH-IJKL-MNOP-QRST-UVXW</string>
</dict>
</plist>
```

In this output ` recovery_password ` is the recovery key for the new encrypted volume, and ` LVUUID ` is the volume UUID for the new CoreStorage volume that has just been created.

# Behind the Scenes

` csfde ` is linked against ` libcsfde.dylib ` and calls undocumented functions present there. As these functions are undocumented they are unsupported and their availability or interface could change in any future OS X update.

` csfde ` is only capable of initializing encryption.

The steps that ` csfde ` uses to initialize encryption are as similar as possible to the steps that OS X takes when the user interacts with the _System Preferences->FileVault_ GUI:

  * ` csfde ` uses public Apple Disk APIs to resolve the BSD partition string into a higher level disk structure.
  * ` csfde ` uses undocumented functions in ` libcsfde ` to create a FDE recipe. ` csfde ` supplies disk, user credentials, and other static data to the recipe building functions in ` libcsfde `, which ultimately produces the recipe object.
  * ` csfde ` passes the disk recipe to the Apple CoreStorage ` convertDisk ` method which causes volumes and encryption to be initialized. Encryption of the volume itself does not begin until system reboot. CoreStorage calls back to ` csfde ` to supply it information once disk setup is complete. This information includes the recovery key and new volume ID for the volume to be encrypted.
  * ` csfde ` checks return status and information from CoreStorage.  It then exits with a specific exit status and output to stdout or stderr as described in the Output section.
