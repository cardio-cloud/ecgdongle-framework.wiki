# 0 About
ECG Dongle framework for Android is provided as separate application, that holds service that interacts with ECG Dongle. 
Use ECG Dongle Framework library, described here, to interact with ECG Dongle Framework service.

You can check [Example Activity](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelibtestapp/src/main/java/ru/nordavind/ecgdonglelib/testapp/MainActivity.java) for examples on how to use ECG Dongle Framework.

# 1 Data structure
The data obtained from ECG Dongle are presented in the form of integer samples. Usually samples are 16-bit integers, but it is subject to change. Samples are stored as 32-bit java ints.

Samples are provided in [DongleDataChunk](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/DongleDataChunk.html) objects. Each DongleDataChunk contains samples for some period of time for all [leads](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/Lead.html), available with connected ECG Dongle device.

Usually, DongleDataChunk contains 100 samples for each lead, but this amount might be changed.
ECG Dongle has some hardware leads. Some leads might be calculated. For example, basic ECG Dongle has II and III hardware leads, and I, aVR, aVL, aVF leads are calculated. DongleDataChunk is able to return data samples and calculated values in millivolts.

Hardware leads are called channels.

[DongleLeadConfiguration](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/DongleLeadConfiguration.html) object holds info on lead configuration for the ECG Dongle. 

[ChannelDescriptorLib](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/ChannelDescriptorLib.html) holds information about samples in DongleDataChunk for specific channel. That includes amount of samples per each DongleDataChunk, period, frequency, coefficients required to convert samples to millivolts etc.

[DongleIdentity](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/DongleIdentity.html) object holds info on current ECG Dongle device (part id, firmware version, boot version, bumber of channels).

[ScanFilterInfo](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/filter/ScanFilterInfo.html) object holds info on currend filter settings. Use [FilterSettings](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/filter/FilterSettings.html) to change those filter settings. Filters might include Rejection filter that filter power pickups and should be set to powerline frequency of area, where ECG Dongle is used.

[ScanConfig](https://cardio-cloud.github.io/ecgdongle-framework/android/ru/nordavind/ecgdonglelib/scan/ScanConfig.html) holds all info on current scan: DongleLeadConfiguration, ChannelDescriptorLib(s), DongleIdentity, ScanFilterInfo.

# 2 Work with ECG Dongle Framework

You can interact with ECG Dongle Framework with ECG Dongle Framework library described here.

All interaction goes through sinle-instance ServiceWrapper that implements IECGDongleServiceWrapper.
ServiceWrapper is designed to be used as single-instance, but it is lazy-initialised and you can use is as you wish.

ServiceWrapper has some callbacks that are called on different events.

## 2.1 Ensure ECG Dongle framework is installed
Call isServiceAppInstalled() to check, whether ECG Dongle Framework app installed.
getGooglePlayServiceAppUri() method returns Uri of ECG Dongle Framework app in Google Play.

```
if (!ServiceWrapper.getInstance().isServiceAppInstalled(this)) {
    new AlertDialog.Builder(this)
            .setTitle("Alert")
            .setMessage("Need to install lib app to work with ECG Dongle")
            .setPositiveButton("Install", new DialogInterface.OnClickListener() {
                @Override
                public void onClick(DialogInterface dialog, int which) {
                    Uri uri = ServiceWrapper.getInstance().getGooglePlayServiceAppUri();
                    Intent intent = new Intent(Intent.ACTION_VIEW, uri);
                    startActivity(intent);
                }
            })
            .show();
}
```
## 2.2 Set callbacks for ServiceWrapper

ServiceWrapper has a set of callbacks that are called for all kinds of events. Use set<Event>Listener to set callbacks.
```
ServiceWrapper.getInstance()
        .setOnConnectedToServiceListener(...)
        .setOnDeviceConnectedListener(...)
        .setOnDeviceDisconnectedListener(...)
        .setOnGotDevicesListener(...)
        .setOnScanStartedListener(...)
        .setOnScanStoppedListener(...)
        .setOnFailedToStartScanListener(...)
        .setOnNextDataReplyListener(...)
        .setOnScanFiltersUpdatedListener(...)
        .setOnDisconnectedFromServiceListener(...);
```

## 2.3 Connect and disconnect to ECG Dongle framework

Active connection to ECG Dongle Framework Service is required for any interaction with ECG Dongle.

Call `ServiceWrapper.getInstance().init()` to bind ServiceWrapper to ECG Dongle Framework service. 
OnConnectedToServiceListener is called when ServiceWrapper connected to ECG Dongle Framework service.
Then ECG Dongle Framework service sends list of currently connected ECG Dongle devices and OnGotDevicesListener is called.

The `OnConnectedToServiceListener.onConnectedToService(...)` is callen on UI thread and receives:

`minProtoVersion` and `maxProtoVersion` -- min and max protocol version supported by installed ECG Dongle Framework.

`serviceVersionCode` and `serviceVersionName` -- version code and version name of installed ECG Dongle Dongle Framework.

`subscriptionState` -- subscription state. TBD.

Call `ServiceWrapper.getInstance().isConnected()` to check, whether ServiceWrapper is bound to ECG Dongle Framework service.

Call `ServiceWrapper.getInstance().release()` to unbind service.
If you do not call release(), then connection to ECG Dongle Framework service will be maintained untill you app is killed by Android (See [Processes and Application Lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle)).

## 2.4 Ensure user has valid subscription

TBD

## 2.5 Get list of devices

Call `ServiceWrapper.getInstance().queryForDevices` to get list of available (connected) ECG Dongle device.
OnGotDevicesListener is called with results.

The `OnGotDevicesListener.onGotDevices(...)` is called on UI thread and receives a list of connected devices.

Note: results always holds at least Demo device.

## 2.5.1 Demo device

You can use Demo device for testing and demo. Demo device is a virtual device that provides some nice cardiogram data.
Demo device has 2 hardware leads (II and III) and 4 calculated leads (I, aVR, aVL, aVF).

Demo device has deviceType set to [ECGDongleType](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/ECGDongleType.java).Demo

You can use demo device without subscription. Demo device does not use filters and does not emulate filter change.

## 2.6 Listen to device connected/disconnected events

Call
```
ServiceWrapper.getInstance()
        .setOnDeviceConnectedListener(...)
        .setOnDeviceDisconnectedListener(...);
```
to set divice connected/disconnected listeners.

`OnDeviceConnectedListener.onDeviceConnected(...)` and `OnDeviceDisconnectedListener.onDeviceDisconnected(...)` are called on UI thread and receive connected/disconnected device and list of currently connected devices.

## 2.7 Start scan

First create [FilterSettings](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/FilterSettings.java) object. 

Filters include:
1. Low pass filter at 35 of 100 Hz.
2. High Pass filter at 0.1 Hz.
3. Median filter
4. Band-rejection filter at 50 or 60 Hz. It is used to remove powerline pickup. It is not used if Low-pass filter is set to 35 Hz.

FilterSettings object holds 4 parameters:
1. `doFilter` &mdash; set to true to enable filters.
2. `upperFrequency` &mdash; Low Pass Filter frequency. 35 or 100 Hz.
3. `rejectionFilterFrequency` &mdash; frequency for band-rejection filter
4. `rejFilterQ` &mdash; quelity for band-rejection filter. Between 24 and 100.

Call `ServiceWrapper.getInstance().startScan(device, filterSettings)` with selected device and prepared FilterSettings object.

The `OnScanStartedListener.onScanStarted(@NonNull ECGDongleDevice device, @NonNull ScanConfig scanConfig)` is called on UI Thread if ECG Dongle scan successfully started.

After that `OnNextDataReplyListener.onNextDataReply(@NonNull DongleDataChunk dataReply)` is called on _non-ui_ thread for every data chunk received from ECG Dongle Framework service.

If ECG Dongle Framework fails to start scan, then `OnFailedToStartScanListener.onFailedToStartScan` or `OnScanStoppedListener.onScanStopped` is called on UI thread.

In that case `ECGDongleDevice device` parameter identifies device that ECG Dongle Framework tried to start scan with.
See [FailedToStartScanReason](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/FailedToStartScanReason.java) and
[DongleStopReason](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/DongleStopReason.java) for reason explanation.

There is a special case on some devices. The reason is that on some devices ECG Dongle Framework can't send more then one command to ECG Dongle, but we need to send some commands to ECG Dongle before starting scan. We have a special workaround for those devices, but user should reconnect ECG Dongle several times before ECG Dongle Framework becomes able to start scan on that Android device. So, if you get DongleStopReason.SHOULD_RECONNECT_DEVICE, please ask user to reconnect ECG Dongle and start scan again.

## 2.8 Start scan with Access Code.

You can set Access Code when starting scan: `ServiceWrapper.getInstance().startScan(device, filterSettings, accessCode)`.
If device's access code does not match the one you've specified, the device will fail to start scan.
A `IECGDongleServiceWrapper.OnFailedToStartScanListener.onFailedToStartScan(device, failedToStartReason, stopReason)` will be called, with `failedToStartReason` == `FailedToStartScanReason.BAD_ACCESS_CODE`.

## 2.9 Stop scan

Scan is stopped after `ServiceWrapper.getInstance().stopCurrentScan()` is called or in some other situations. For example when ECG Dongle device is disconnected from Android smartphone.

`OnScanStoppedListener.onScanStopped()` is called when ECG Dongle Framework stopped scanning. 
Callback receives ECGDongleDevice, ScanConfig and int stopReason. See [DongleStopReason](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/DongleStopReason.java) for details.

## 2.10 Change scan filters

You can change scan filters while ECG Dongle Framework runs scan. To do that prepare new FilterSettings object and call `ServiceWrapper.getInstance().setFilters()`. 

The `OnScanFiltersUpdatedListener.onScanFiltersUpdatedListener()` callback is called after filters actually changed. the method receives [ScanFilterInfo](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/ScanFilterInfo.java) and updated [ScanConfig](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/scan/ScanConfig.java).

ScanFilterInfo holds a list of [IFilter](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/IFilter.java) objects.

You can call `describeEn()` method for `ScanFilterInfo` and each `IFilter` object. The method returns short string description of a filter ot filter set. 

[Filter](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/Filter.java) class is used to represent High-pass and low-pass filter and holds `double frequency` field.
[MedianFilter](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/MedianFilter.java) is used to represent Median filter and holds `int order` field. 
[RejectionFilter](https://github.com/cardio-cloud/ecgdongle-framework/blob/master/android/ecgdonglelib/src/main/java/ru/nordavind/ecgdonglelib/filter/RejectionFilter.java) is used to represent band-rejection filter and holds `double frequency`, `int rejQuality`, `int rej_f`, `int rej_q` fields 


## 2.11 GC and DongleDataChunk recycling

IF GC is not a n issue for you, skip this part.
If GC is an issue for you and you don't want to make GC angry, you can use DongleDataChunk recycling mechanism. It uses simple counter. DongleDataChunk has `retainCounter` set to 1 when `OnNextDataReplyListener.onNextDataReply()` is called.
You can call `DongleDataChunk.retain()` and `DongleDataChunk.release()` to increase and decrease `retainCounter` by 1.
If `retainCounter` becomes 0, DongleDataChunk gets recycled and can be used again for new data.
Usage example:

```
    // Retain chunk
    chunk.retain();
    handler.post(new Runnable() {
        @Override
        public void run() {
            // Do something with chunk
            ....
            // And release it
            chunk.release();
        }
    });
```
And call `DongleDataChunk.release` at the end of OnNextDataReplyListener.onNextDataReply().

If GC is not an issue for you, you can simply don't call `retain()` and `release()` methods.