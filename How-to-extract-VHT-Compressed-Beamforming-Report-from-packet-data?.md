We assume most of you use **tcpdump** or **Wireshark** to capture wireless packets and save the data as **pcap**.
In this article, we explain the method of extracting VHT Compressed Beamforming Report from a pcap file.

## Convert pcap to JSON
You can execute this conversion with `tshark` command.  Let `sample.pcap` is your targeted pcap file.  You should execute the command below:

`tshark -nr sample.pcap -Y 'wlan.fc.type_subtype == 0x000e && wlan.ta == XX:XX:XX:XX:XX:XX' -T json > sample.json`

then you'll get `sample.json`.

The argument `-Y` represents packet filtering.<br>`wlan.fc.type_subtype == 0x000e` means only packets whose subtype is 14 (**Action No Ack**) will be extracted.<br>`wlan.ta == XX:XX:XX:XX:XX:XX` refers the address of the device connected to an AP.  `XX:XX:XX:XX:XX:XX` is MAC address.

If you want to filter the result with another conditions, check this page (https://www.wireshark.org/docs/man-pages/wireshark-filter.html) and write your own filtering argument.

## Run json2csi.py
Now you get `sample.json`.  Next you can execute `json2csi.py`.

### Usage
`python json2csi.py -i <file_name>`

VHT Compressed Beamforming Report has different number of bits depending on the antenna counts and bandwidth.
`json2csi.py` can analyze following combination:

|Tx Antenna|Rx Antenna|Bandwidth|Number of subcarriers|
|---|---|---|---|
|2|3|20MHz|52|

We are promoting development so that more combinations can be supported in the future.