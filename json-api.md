client (js ajax) sends commands:
```
{'commands': [
  'video mode 9',
  'video_matrix connect pattern encoder',
  'video_matrix connect input1 output0',
] }
```
'reset counters' should be defined around here somewhere.

Server returns the state of (maybe) all the things.  For debugging, return the list of commands and the response as if that command had been entered at the console prompt.

Not sure about expensive things, like reading the EDID over i2c. (I'm not sure if this or anything else is a problem.)

"things" fall into two sets:

 1. state is stored in a register listed in csr.csv like 1csr_register,hdmi_in0_resdetection_hres,0xe000b8ac,2,ro1
 1. state is calculated by a server side function:
''' 
bool hdmi_in0_status(void)
https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/hdmi_in0.c#L140
'''

json keys are defined by:

 1. csr.csv - string is split('_') into nested keys and 0,1,2 become lists.
 2. cut/paste/tweak function names:  hdmi_in0_status() becomes {"hdmi": {"in": [ { "status":  

A bit of example of what parsing csr.csv looks like:

```
litex-renode$ python3 generate-renode-scripts.py ~/temp/csr.csv  --json-file x.json
  "hdmi": {
    "in": [
      {
        "chansync": {
          "channels": {
            "synced": {
              "size": "1",
              "name": "hdmi_in0_chansync_channels_synced",
              "address": "0xe000b0a8",
              "r": "ro"
            }
          }
        },
        "dma": {
          "ev": {
            "enable": {
              "size": "1",
              "name": "hdmi_in0_dma_ev_enable",
              "address": "0xe000b100",
              "r": "rw"
            },
            "status": {
              "size": "1",
              "name": "hdmi_in0_dma_ev_status",
              "address": "0xe000b0f8",
```