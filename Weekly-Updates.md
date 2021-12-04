## 09.10.2021

This week, my goal was to get the repository to a place where the kernel can at least be compiled. This involved importing the initial kernel tree into the repository, as well as creating a defconfig file for clover. Next week, I hope to continue to port the features from the kernel to my specific device. As of right now, the main holdup is that the device will not boot when the kernel is flashed. This is the major hurdle for the entire project, as once the kernel boots it will be far easier to ensure all kernel features are functioning properly.

## 09.17.2021
This week, my main goal was to test the feasibility of the kernel I was building. After being unable to make clover boot with the kernel I was working on, I ultimately had to a different kernel tree. I was able to successfully build for clover using this tree, and the working ROM can be found here (https://www.androidfilehost.com/?fid=7161016148664808878). That being said, since this build is now in a relatively stable state, I will be switching the device I'm working on to the Samsung Galaxy S5, or klte. While this device is currently in a booting state, there are some bugs present which prevent this build from being completely stable. Over the next week, I hope to make progress on the functionality of the hardware keys. As of right now, they are functional but do not light up, which is what I hope to fix. The major hurdle this week was changing my project, as it took a bit of time to run the test compilations to test the feasibility of the clover kernel and port the klte tree into the class GitHub.

## 09.24.2021
Medical absence.

## 10.1.2021
Medical absence.

## 10.8.2021
Merged the source code for Havoc 4.9 and completed a build with the updated ROM source. Additionally, I tried to modify some of the configuration files to potentially get the hardware keys working better. As of yet though, the hardware keys are still not fully functional. I have also spent a great amount of time trying to test the newly updated ROM to see if there are any bugs other than the hardware keys that need to be worked out.

## 10.15.2021
Tested to see if softkey functionality could be added through Magisk modifications. Magisk is a root access tool for Android that allows modifications to be installed, so the build needed to be first tested to ensure Magisk compatibility, then various modifications were tested to see if any progress could be made on softkey backlights. Additionally, extensive testing on compatible GApps, or Google Apps, packages was done to find a package that was completely compatible with the build. 

## 10.22.2021
Partially solved the issue of the backlights not illuminating. While I can now control if they light up, I am not yet able to enable the lights while also having softkeys as an option. Next week, I hope to build for all the global variants of the Galaxy S5, as well as to look into potential solutions for implementing hardware key control into the Settings app.

## 10.29.2021
Spent most of my time this week merging the source code for Havoc 4.10 and ensuring the new build was stable. Additionally, I began trying to create builds that include hardware key settings in the Settings app. As of yet, the first two builds were unsuccessful, but hopefully progress can be made in future builds. 

## 11.5.2021
This week I continued my work on the hardware keys. I compiled a build that attempted to add button customizations into the Configuration Center instead of the general settings app. This, unfortunately, didn't work, so I reached out to another developer for the S5 to see if they have any suggestions as to how to implement the hardware key settings successfully. Next sprint I hope to make some more progress on the hardware keys, as Havoc 4.10 looks to be the last feature build for Android 11, so this can be the final version once I get it to a stable point.

## 11.12.2021
This week I spent a great deal of time working on the config files that determine the characteristics of the hardware keys. I was able to enable the softkeys, but the functionality is not yet perfect. Additionally, the lights of the hardware keys still stay enabled when the softkeys are enabled. I hope to further look into the config settings to hopefully find a configuration where both features work well. I also completed builds for all the other variants of klte so this ROM can be used on all Galaxy S5s. Finally, I was able to natively integrate GApps into the ROM. Although the GApps package worked well, it did cause the keyboard apk to be deleted, which will need to be dealt with in future builds. Ultimately, the main things hindering progress at this point is a lack of documentation on the config options, but other than that I believe the bugs I'm currently experiencing will be able to be solved.

## 11.19.2021
This week I, unfortunately, ran into some unanticipated issues which temporarily slowed my development. I've been using Google's Compute Engine cloud service to compile the ROM builds, and that has a $300 free trial which unfortunately ran out this week. Though I was expecting this and prepared to transfer my system into a new account once the trial ran out, it seems Google has put limitations around creating free trial machines on new accounts. Because of this, I have been unable to create a new machine for the last few days. I will continue to work to find a solution to this problem, but as of now it's preventing me from completing any further builds.

## 11.26.2021
This week, the primary objective was creating a new Google Cloud Compute account to once again gain access to a Linux machine which with I can compile the ROM. Unfortunately, Google seemed to prevent users from getting free credit by creating multiple accounts, so I was forced to pay for a machine for the rest of the semester so I can finish the project. Nonetheless, it took until Friday to figure out why I was no longer getting a $300 free credit from Google, and to once again recreate the build environment. This week, I also started work on a simple website for the presentation of my project that connects to the QR code on my presentation. Next sprint, I really hope to be able to actually make some progress on the ROM and hopefully get everything completed before the last sprint.

## 12.3.2021
This last week was very busy, but I ultimately got the ROM to the most stable state it's been in this entire project. I managed to recreate my Google Cloud Compute machine, but then had to go through the process of recreating the entire build environment. While that was being created, I also created two websites within the project repository that provide some more information about the ROM. Then, once the build environment was created, I needed to merge and ensure compatibility with the new Havoc 4.11 update, and complete builds for all of the variants. Then, once those builds were completed, I once again decided to try to fix the hardware keys using a commit I had found from a different device, and created a test build. Once this commit was shown to work, I then completed the final builds for all nine variants.