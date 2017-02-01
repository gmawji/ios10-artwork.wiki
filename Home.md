# ios10-artwork Wiki!

### Purpose of this Wiki
Instructions on how to use the car commands and to remove them from the README

## How-To
#### Dependencies
1. Jailbroken iPhone
2. Anemone

#### Method
You can run the Cardump commands using the following methods:

1. Using mTerminal on your iPhone. Can be found in Cydia, it's on a default repo.
2. SSH via Terminal on your Mac or a PC equivalent. Make sure to **ssh root@**.

*By default the commands save the dumped data to /var/mobile/Documents/cardump*

You can change this to wherever you like.

#### Cardump syntax

```cardump [option] [path-to-save] [path-to-assets.car]```

**--dumpall** is the option we use here.

**You can run ```$ cardump``` to see other options**

## Cardump Commands
#### CoreServices
```cardump --dumpall /var/mobile/Documents/cardump/com.apple.springboard /System/Library/CoreServices/SpringBoard.app/Assets.car```

#### Frameworks
```cardump --dumpall /var/mobile/Documents/cardump/com.apple.AVKit /System/Library/Frameworks/AVKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.AddressBookUI /System/Library/Frameworks/AddressBookUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.ContactsUI /System/Library/Frameworks/ContactsUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.eventkitui /System/Library/Frameworks/EventKitUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MapKit /System/Library/Frameworks/MapKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MediaPlayer /System/Library/Frameworks/MediaPlayer.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.messageui /System/Library/Frameworks/MessageUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.PhotosUI /System/Library/Frameworks/PhotosUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.quicklook /System/Library/Frameworks/QuickLook.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.ReplayKit /System/Library/Frameworks/ReplayKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.SafariServices /System/Library/Frameworks/SafariServices.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.sociald.Social /System/Library/Frameworks/Social.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.uikit.Artwork /System/Library/Frameworks/UIKit.framework/Artwork.bundle/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.uikit.CarPlayArtwork /System/Library/Frameworks/UIKit.framework/CarPlayArtwork.bundle/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.VideoSubscriberAccount.VideoSubscriberAccountFramework /System/Library/Frameworks/VideoSubscriberAccount.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.sociald.Social /System/Library/Frameworks/Social.framework/Assets.car```

#### PrivateFrameworks

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.ControlCenter /System/Library/PrivateFrameworks/ControlCenterUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.ControlCenterUIKit /System/Library/PrivateFrameworks/ControlCenterUIKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.chatkit /System/Library/PrivateFrameworks/ChatKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.CameraUI /System/Library/PrivateFrameworks/CameraUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.VoiceMemos.framework /System/Library/PrivateFrameworks/VoiceMemos.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.Stocks /System/Library/PrivateFrameworks/Stocks.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.UserNotificationsUIKit /System/Library/PrivateFrameworks/UserNotificationsUIKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.UpNextWidget /System/Library/PrivateFrameworks/UpNextWidget.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.iCloudQuotaUI /System/Library/PrivateFrameworks/iCloudQuotaUI.framework/Assets.car```

//empty
```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MobileMusicPlayer.MusicCarDisplayUI /System/Library/PrivateFrameworks/MusicCarDisplayUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.weather-framework /System/Library/PrivateFrameworks/Weather.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.TVMLKit /System/Library/PrivateFrameworks/TVMLKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.ios.StoreKitUI /System/Library/PrivateFrameworks/StoreKitUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.VideosExtras /System/Library/PrivateFrameworks/VideosExtras.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.SpringBoardUIFramework /System/Library/PrivateFrameworks/SpringBoardUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.HealthUI /System/Library/PrivateFrameworks/HealthUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.TelephonyUI /System/Library/PrivateFrameworks/TelephonyUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.SpotlightUI /System/Library/PrivateFrameworks/SpotlightUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.SiriUI /System/Library/PrivateFrameworks/SiriUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.SearchUI /System/Library/PrivateFrameworks/SearchUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.PhotosUICore /System/Library/PrivateFrameworks/PhotosUICore.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.PhotoLibrary /System/Library/PrivateFrameworks/PhotoLibrary.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MediaPlayerUI /System/Library/PrivateFrameworks/MediaPlayerUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.CameraUI /System/Library/PrivateFrameworks/CameraUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.preferences-ui-framework /System/Library/PrivateFrameworks/PreferencesUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.BatteryCenter /System/Library/PrivateFrameworks/BatteryCenter.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MediaSocial /System/Library/PrivateFrameworks/MediaSocial.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.MapsSupport /System/Library/PrivateFrameworks/MapsSupport.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.Memories /System/Library/PrivateFrameworks/Memories.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.FitnessUI /System/Library/PrivateFrameworks/FitnessUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.RemindersUI /System/Library/PrivateFrameworks/RemindersUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.FlightUtilities /System/Library/PrivateFrameworks/FlightUtilities.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.PlacesKit /System/Library/PrivateFrameworks/PlacesKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.Pegasus /System/Library/PrivateFrameworks/Pegasus.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.CoreSuggestionsUI /System/Library/PrivateFrameworks/CoreSuggestionsUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.icloud.FMFUI /System/Library/PrivateFrameworks/FMFUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.helpkit /System/Library/PrivateFrameworks/HelpKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.VoiceTriggerUI /System/Library/PrivateFrameworks/VoiceTriggerUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.icloud.FMCoreUI /System/Library/PrivateFrameworks/FMCoreUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.CloudDocsUI /System/Library/PrivateFrameworks/CloudDocsUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.AnnotationKit /System/Library/PrivateFrameworks/AnnotationKit.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.HomeUI /System/Library/PrivateFrameworks/HomeUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.FuseUI /System/Library/PrivateFrameworks/FuseUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.GameCenterUI /System/Library/PrivateFrameworks/GameCenterUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.AuthKitUI /System/Library/PrivateFrameworks/AuthKitUI.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.CoreRoutine /System/Library/PrivateFrameworks/CoreRoutine.framework/Assets.car```

```cardump --dumpall /var/mobile/Documents/cardump/com.apple.Contacts.ContactsUICore /System/Library/PrivateFrameworks/ContactsUICore.framework/Assets.car```