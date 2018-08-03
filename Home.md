### Guides

Iwown Upgrade Assistant is an application focused on firmware upgrades for Iwown's BLE devices. It's like a demo app that solves the problem of device upgrades you face.

**Notice**: *The concurrency and stability of the services that this app depends on are not guaranteed. Please do not use them in production environments.*

### Platform && Upgrade method

Because Iwown's BLE products use different hardware service platform technologies, all the equipment upgrade plans will be different.

##### Nordic DFU

* Know-why
  - Let the device enter the DFU state by command
  - 
* Representative Products

* SDK Files

* Critical Process

1.Unzip DFUCode.zip, drag DFU、SSZip file into your project， like:
![Img-2](http://wechat.iwown.com/html/sdkdocs/img/Img2-6-1.png)

2.Send the .hex/.zip file to your app’s sandbox. PS: the .hex file is not universal ,you must use correct firmware and smart band ,or it’s will broken。
 there is a firmware file  named I5PLUS_V5.1_V2.1.2.3.hex in SDK. it could be used for Bracelet named Bracel01* or Bracel05* . You must use right firmware in production.
 
![Img-](http://wechat.iwown.com/html/sdkdocs/img/Img2-6-2.png)

3.Connect device， send upgrade cmd .call method like this: 
`[[BLELib3 shareInstance] deviceUpdate]；`

4.Instance DFUOperations && DFUHelper，

```objc   
_dfuOperations = [[DFUOperations alloc] initWithDelegate:self];   
_dfuHelper = [[DFUHelper alloc] initWithData:_dfuOperations];      
_dfuFWType = APPLICATION;              
_percentage = 0;
```
    
Instance CBCentralManager，scan and connect the device on DFU state，the service’s uuid of the device on DFU state recorded in Utility.m file。

```objc
NSArray *sIDs = [NSArray arrayWithObjects:[CBUUID UUIDWithString:dfuServiceUUIDString], nil];
NSDictionary *options = [NSDictionary dictionaryWithObjectsAndKeys:[NSNumber numberWithBool:YES], CBCentralManagerScanOptionAllowDuplicatesKey, nil];
[central scanForPeripheralsWithServices:sIDs options:options];
```

After connected，perform upgrade method , you must input the firmware’s file path. like：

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

  7. progress of upgrade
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

* Representative Products

* SDK Files

* Critical Process

* Links
 - [NORDIC DFU](https://github.com/NordicSemiconductor/IOS-nRF-Toolbox)
 - [NORDIC DFU xcode9.2](https://www.jianshu.com/p/eb5b1e26adf7)

##### Dialog SUOTA

* Know-why

* Representative Products

* SDK Files

* Critical Process

##### MTK SUOTA

* Know-why

* Representative Products

* SDK Files

* Critical Process

##### MTK EPO

* Know-why

* Representative Products

* SDK Files

* Critical Process