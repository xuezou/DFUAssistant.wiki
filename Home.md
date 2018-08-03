### Guides

Iwown Upgrade Assistant is an application focused on firmware upgrades for Iwown's BLE devices. It's like a demo app that solves the problem of device upgrades you face.

**Notice**: *The concurrency and stability of the services that this app depends on are not guaranteed. Please do not use them in production environments.*

### Platform && Upgrade method

Because Iwown's BLE products use different hardware service platform technologies, all the equipment upgrade plans will be different.

##### Nordic DFU

* Know-why
  - Let the device enter the DFU state by command
  - Scan device in DFU state
  - Send firmware file to device through BLE
  - Device reboot in new version
  
* Representative Products
	
  - [I5Plus](http://www.iwown.com/埃微i5%20Plus.html)
  - [蛋卷](http://www.iwown.com/埃微i6%20Pro.html)

* SDK Files
 
  	![nordic_dfu_files](http://wechat.iwown.com/html/sdkdocs/sdk5_img/nordic_dfu_files.png)

* Critical Process
  - 1.Unzip DFUCode.zip, drag DFU、SSZip file into your project， like:
	![Img-2](http://wechat.iwown.com/html/sdkdocs/img/Img2-6-1.png)

  - 2.Send the .hex/.zip file to your app’s sandbox. PS: the .hex file is not universal ,you must use correct firmware and smart band ,or it’s will broken。
 there is a firmware file named [3I5PLUS_V5.1_V2.1.3.2.hex](http://betaapi.iwown.com:8088/files/3I5PLUS_V5.1_V2.1.3.2.hex). it could be used for Bracelet named Bracel01* or Bracel05* . You must use right firmware in production.      
 	![Img-](http://wechat.iwown.com/html/sdkdocs/img/Img2-6-2.png)

 - 3.Connect device，send upgrade cmd ,"21ff0300" ,or call method by BLEMidAutumn SDK like this: 
`[self.bleSolstice deviceUpgrade]；`

 - 4.Instance DFUOperations && DFUHelper，
 
	```objc   
		_dfuOperations = [[DFUOperations alloc] initWithDelegate:self];   
		_dfuHelper = [[DFUHelper alloc] initWithData:_dfuOperations];      
		_dfuFWType = APPLICATION;              
		_percentage = 0;
	```
 - 5.Instance CBCentralManager，scan and connect the device on DFU state，the service’s uuid of the device on DFU state recorded in Utility.m file。

	```objc
		NSArray *sIDs = [NSArray arrayWithObjects:[CBUUID UUIDWithString:dfuServiceUUIDString], nil];
		NSDictionary *options = [NSDictionary dictionaryWithObjectsAndKeys:[NSNumber numberWithBool:YES], CBCentralManagerScanOptionAllowDuplicatesKey, nil];
		[central scanForPeripheralsWithServices:sIDs options:options];
	```

 - 6.After connected，perform upgrade method , you must input the firmware’s file path. like：

	```objc
		if (_canDFUType == 1) {
		   [_dfuOperations performDFUOnFile:[NSURL fileURLWithPath:_selectUrlString] firmwareType:_dfuFWType];
		}
	```

	If you want app perform upgrade method automatically .You will advised add a delay method for smart band do some jobs. like this:

	```objc
	#pragma mark - Central Manage Delegate
	- (void)centralManager:(CBCentralManager *)central didDiscoverPeripheral:(CBPeripheral *)peripheral advertisementData:(NSDictionary *)advertisementData RSSI:(NSNumber *)RSSI
	{
	    // Scanner uses other queue to send events. We must edit UI in the main queue
	        // Add the sensor to the list and reload deta set
	    ScannedPeripheral* sensor = [ScannedPeripheral initWithPeripheral:peripheral rssi:RSSI.intValue];
	    _dfuFWType = APPLICATION;
	    NSLog(@"%@",peripheral.name);
	    if (peripheral.name != nil) {
	        if ([peripheral.name isEqualToString:@"I5+-DFU"]) {
	            _dfuFWType = BOOTLOADER;
	        }else {
	            _cfName = [self getFWNameByPeripheral:peripheral];
	        }
	        [NSThread sleepForTimeInterval:3.0];
	    }
	    
	    if (_cfName && ![_cfName containsString:_fwModel]) {
	        return;
	    }
	    
	    if (![peripherals containsObject:sensor])
	    {
	        [peripherals addObject:sensor];
	    }
	    else
	    {
	        sensor = [peripherals objectAtIndex:[peripherals indexOfObject:sensor]];
	        sensor.RSSI = RSSI.intValue;
	    }
	    
	    NSLog(@"didDiscoverPeripheral: %@, %@",advertisementData,peripheral);
	    [self performSelectorOnMainThread:@selector(scanForPeripherals:) withObject:(id)NO waitUntilDone:YES];
	
	    _dfuError = DFUErrorConnectTimeOut;
	    if (_dfuOperations){
	        [_dfuOperations setCentralManager:bluetoothManager];
	        [_dfuOperations connectDevice:peripheral];
	    }
	}
	
	```

  - 7. progress of upgrade
Implement the callback methods in  @protocol DFUOperationsDelegate
	
	```objc
	- (void)onTransferPercentage:(int)percentage
	{
	    NSLog(@"******onTransferPercentage %d",percentage);
	    if (_percentage == percentage)
	    {
	        return;
	    }
	    _percentage = percentage;
	    
	    dispatch_async(dispatch_get_main_queue(), ^{
	        [self updateUIPercent:percentage];
	    });
	}
	```

##### Nordic DFU (Colorful)

* Know-why

	Same like Nordic DFU.

* Representative Products
	
 - [i6HR-C](http://www.iwown.com/埃微i6HR-C彩屏手环.html)
	
* SDK Files

 - [NORDIC DFU](https://github.com/NordicSemiconductor/IOS-nRF-Toolbox)

* Critical Process

```
- (void)startDfuWithPeripheral:(CBPeripheral *)peril {

    NSURL *url = [self getZipFileUrl];
    if (!url) {
        [self updateUIFail];
        return;
    }
    //create a DFUFirmware object using a NSURL to a Distribution Packer(ZIP)
    DFUFirmware *selectedFirmware = [[DFUFirmware alloc] initWithUrlToZipFile:url];// or
    //Use the DFUServiceInitializer to initialize the DFU process.
    DFUServiceInitiator *initiator = [[DFUServiceInitiator alloc] initWithCentralManager:self.bluetoothManager target:peril];
    DFUServiceInitiator *seInitiator = [initiator withFirmware:selectedFirmware];
    // Optional:
    // initiator.forceDfu = YES/NO; // default NO
    // initiator.packetReceiptNotificationParameter = N; // default is 12
    initiator.logger = self; // - to get log info
    initiator.delegate = self; // - to be informed about current state and errors
    initiator.progressDelegate = self; // - to show progress bar
    // initiator.peripheralSelector = ... // the default selector is used
    
    DFUServiceController *controller = [initiator start];
    NSLog(@"%@ === %@",seInitiator,controller);
}
```

* Other Links
 - [NORDIC DFU xcode9.2](https://www.jianshu.com/p/eb5b1e26adf7)

##### Dialog SUOTA

* Know-why
 - Connect device 
 - Send .img file by service @"FEF5";

* Representative Products
	
 - [i6HR](http://www.iwown.com/埃微i6%20HR.html)

* SDK Files

  	![nordic_dfu_files](http://wechat.iwown.com/html/sdkdocs/sdk5_img/dialog_suota_files.png)
  	
* Critical Process

##### MTK SUOTA

* Know-why
 
 [FOTA](https://en.wikipedia.org/wiki/Over-the-air_programming)

* Representative Products

 - [P1](http://www.iwown.com/能量手表P1)

* SDK Files

  ![mtk_fota_files](http://wechat.iwown.com/html/sdkdocs/sdk5_img/mtk_fota_files.png)

* Critical Process

 - Use Fota api.
 - More detail in BtNotify_v1.0.pdf

* Links
  
  [BtNotify_v1.0.pdf](http://wechat.iwown.com/html/sdkdocs/pdf/BtNotify_v1.0.pdf)
 
##### MTK EPO

* Know-why	
	Reverse resolution of the star map to help GPS quickly locate during cold start

* Representative Products

	- P1 Watch
	- R1 EarPhone

* SDK Files
	
	*Same With FOTA*

* Critical Process

 - Download epo file in [epo_download_url](https://api6.iwown.com/epo_download/EPO_GPS_3_1.DAT) 
 - Use BtNotify api.
 - More detail in BtNotify_v1.0.pdf

### Declaration

BtNotify_v1.0.pdf 的知识产权属于MTK公司，此处只是为了方便开发者快速实现产品，侵权即删。