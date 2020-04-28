We assume most of you use **tcpdump** or **Wireshark** to capture wireless packets and save the data as **pcap**.
In this article, we explain the method of extracting VHT Compressed Beamforming Report from a pcap file.

## Convert pcap to JSON
You can execute this conversion with `tshark` command.  Let `sample.pcap` is your targeted pcap file.  You should execute the command below:

`tshark -nr sample.pcap -Y 'wlan.fc.type_subtype == 0x000e' -T json > sample.json`

then you'll get `sample.json`.  The argument `-Y` represents packet filtering.  `wlan.fc.type_subtype == 0x000e` means only packets whose subtype is 14 (**Action No Ack**) will be extracted.

If you want to filter the result with destination address, source address or frame time, check this page (https://www.wireshark.org/docs/man-pages/wireshark-filter.html) and write your own filtering argument.

## Run json2csi.py
Now you get `sample.json`.  Next you can execute `json2csi.py`.

### Usage
`python json2csi.py`