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

 1. state is stored in a register listed in csr.csv like `hdmi_in0_resdetection_hres`
 1. state is calculated by a server side function:

```
bool hdmi_in0_status(void)
https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/hdmi_in0.c#L140
```

json keys are defined by:

 1. csr.csv - string is split('_') into nested keys and 0,1,2 become lists.
 2. cut/paste/tweak function names:  hdmi_in0_status() becomes {"hdmi": {"in": [ { "status":  

A bit of example of what parsing csr.csv  hdmi_in0_resdetection_hres looks like:
```
litex-renode$ python3 generate-renode-scripts.py ~/temp/csr.csv  --json-file x.json
{
  "hdmi": {
    "in": [
      {
        "resdetection": {
          "vres": 1280,
          "hres": 720
```
if path[-1] in ['reset', 'issue', 'en']: return - ignored because some (not all) collides with the value of the key above it.  If this is a problem, it will get worked out when we bump into it.
```
csr_register,ctrl_reset,0xe0000000,1,rw
csr_register,ctrl_scratch,0xe0000004,4,rw
csr_register,ctrl_bus_errors,0xe0000014,4,ro

csr_register,hdmi_in0_data0_cap_phase,0xe000b838,1,ro
csr_register,hdmi_in0_data0_cap_phase_reset,0xe000b83c,1,rw

csr_register,sdram_dfii_pi0_command,0xe0004004,1,rw
csr_register,sdram_dfii_pi0_command_issue,0xe0004008,1,rw

csr_register,hdmi_in1_edid_hpd_notif,0xe000d000,1,ro
csr_register,hdmi_in1_edid_hpd_en,0xe000d004,1,rw
```

EDID, DNA, MAC, etc: bytes will be sent encoded per http://json.org/  -    chr(65): "A", chr(66): "B", chr(10): "\n", chr(11): "\u000b"   The client will encode as hex.


cut/paste/tweaks:

 * CSR_INFO_DNA_ID addr/size
 * opsis_eeprom_mac
 * CSR_INFO_PLATFORM_TARGET

 * encoder_enabled
 * processor_h_active
 * processor_v_active
 * encoder_fps
 * processor_get_source_name(processor_encoder_source)
 * encoder_quality);
```
extern const char* board;
extern const char* target;

extern const char* git_commit;
extern const char* git_branch;
extern const char* git_describe;
extern const char* git_status;
```



