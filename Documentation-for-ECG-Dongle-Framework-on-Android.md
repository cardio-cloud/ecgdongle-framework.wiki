# 0. About.
ECG Dongle framework for Android is provided as separate application, that holds service that interacts with ECG Dongle. Your app can interact with ECG Dongle Framework service with ECG Dongle Framework library, described here.

# 1. Data structure
The data obtained from ECG Dongle are presented in the form of integer samples. Usually samples are 16-bit integers, but it is subject to change. Samples are stored as 32-bit java ints.

Samples are provided in DongleDataChunk objects. Each DongleDataChunk contains samples for some period of time for all channels.

Usually, DongleDataChunk contains 100 samples for each lead, but this amount might be changed.
ECG Dongle has some hardware leads. Some leads might be calculated. For example, basic ECG Dongle has II and III hardware leads, and I, aVR, aVL, aVF leads are calculated. DongleDataChunk is able to return data samples and calculated values in millivolts.

Hardware leads are called channels.

DongleLeadConfiguration object holds info on lead configuration for a ECG Dongle. 

ChannelDescriptorLib holds information about samples in DongleDataChunk for specific channel. That includes amount of samples per each DongleDataChunk, period, frequency, coefficients required to convert samples to millivolts etc.

DongleIdentity object holds info on current ECG Dongle device (part id, firmware version, boot version, bumber of channels).

ScanFilterInfo object holds info on currend filter settings. Use FilterSettings to change those filter settings. Filters might include Rejection filter that filter power pickups and should be set to powerline frequency of area, where ECG Dongle is used.

ScanConfig holds all info on current scan: DongleLeadConfiguration, ChannelDescriptorLib(s), DongleIdentity, ScanFilterInfo.

# 2. Work with ECG Dongle Framework.

You can interact with ECG Dongle Framework with ECg Dongle Framework library described here.

All interaction goes through sinle-instance ServiceWrapper that implements IECGDongleServiceWrapper.
ServiceWrapper is designed to be used as single-instance, but it is lazy-initialised and you can use is as you wish.

## 2.1 Ensure ECG Dongle framework is installed


## 2.2 Connect and disconnect to ECG Dongle framework
## 2.2 Ensure user has valid subscription
## 2.3 Get list of devices
## 2.3.1 Demo device
## 2.4 Listen to device connected/disconnected events
## 2.5 Start scan
## 2.6 Stop scan
## 2.7. Change scan filters
## 2.8. GC and DongleDataChunk recycling