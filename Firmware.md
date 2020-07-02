



### Exploring partitions locally

* Once you have individual partition images, they can be mounted and explored with:
` mount -o ro imagefile destfolder # destfolder must already exist `

* Some images (such as boot.img) require further processing



### Partitions + interesting files:


* boot.img

This contains a ramdisk which has to be extracted 
<will post directions for this later>

The following are a subset of default.prop found in the boot image related to usb and adb debugging:
```                                                                                           
ro.secure=1                                                                                             
security.perf_harden=1                                                                                  
ro.adb.secure=1                                                                                         
ro.allow.mock.location=0                                                                                
ro.debuggable=0                                                                                         
ro.zygote=zygote32      
...
persist.sys.usb.config=none          
```









* system.img - mounted as /system
* * /system/etc 
* * /system/etc/
* * * /system/etc/init.blackcoral.





### Applications found in init scripts
* alexa_app
* alexa_service
* calendar_service
* contact_service
* daily_briefing
* demo_notes
* demo_tasks
* explore_app
* feature_manager
* flynss_app
* health_app
* herald
* jukebox_app
* music_id_app
* notes_app
* notification_app
* phoropter
* quest_app
* showcase
* sky_captain
* social_app
* sportscaster
* tasks_app
* telepath_lens
* telepath_service
* teleprompter
* unicorn
* weather_service


