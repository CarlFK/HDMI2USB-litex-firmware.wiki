Status's and debug stuffs:

```
>status 
input0:  0x0 (@3.69 MHz) (disabled)
input1:  0x0 (@0.00 MHz) (capturing)
output0: 1280x720@50.00Hz from input1 (underflows: 0)
output1: 1280x720@50.00Hz from input1 (underflows: 0)
EDID primary mode:   1280x720@50.00Hz
EDID secondary mode: 1280x720@60.00Hz
encoder: 1280x720 @ 0fps from input1 (q: 85)
ddr: 

"input0:  %dx%d", hdmi_in[01]_resdetection [hres vres]
" (@" REFRESH_RATE_PRINTF " MHz)", 		REFRESH_RATE_PRINTF_ARGS(hdmi_in0_freq_value_read() / 10000))

"/10000" needs to live somewhere.   It is buried in the display code above, so I guess embedded in the display layer is where it lives here too.

if(hdmi_in0_status()) { wprintf(" (capturing)"); 

bool hdmi_in0_status(void)
https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/hdmi_in0.c#L140

static inline unsigned int irq_getmask(void)
#if defined (__lm32__)
	__asm__ __volatile__("rcsr %0, IM" : "=r" (mask));
https://github.com/enjoy-digital/litex/blob/e637aa657b7c1163c7c21c4b972f4aa947406272/litex/soc/software/include/base/irq.h#L89
 
wprintf("output0: ");
	if(hdmi_out0_core_initiator_enable_read()) {
		hdmi_out0_core_underflow_enable_write(1);

hdmi_out0_core_initiator_enable

"%dx%d@" REFRESH_RATE_PRINTF "Hz from %s (underflows: %d)",
			processor_h_active,

processor_h_active comes from m = &video_modes[mode];  which is kinda a constant.  seems odd.

"from input1"
processor_get_source_name(processor_hdmi_out1_source),   Hmmm.. more display layer logic?

encoder: 1280x720 @ 0fps from input1 (q: 85)

if(encoder_enabled)  
"%dx%d @ %dfps from %s (q: %d)",
			processor_h_active,
			processor_v_active,
			encoder_fps,
			processor_get_source_name(processor_encoder_source),
			encoder_quality);
```
https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/ci.c#L465

```
>debug input1 on
HDMI Input 1 debug on
>dvisampler1: PLL locked
dvisampler1: delays calibrated
dvisampler1: phase init OK
dvisampler1: ph:  13    6   14 // charsync:111 [6 7 6] // WER:2186710 2727643 2275119 // chansync:0 // res:0x0
dvisampler1: ph:  12    5   13 // charsync:111 [6 7 6] // WER:2186710 2727643 2275119 // chansync:0 // res:0x0
dvisampler1: ph:  13    4   14 // charsync:111 [6 6 6] // WER:6107331   3 249925 // chansync:0 // res:0x0
dvisampler1: ph:  12    3   13 // charsync:111 [6 6 6] // WER:5967753   0 676289 // chansync:0 // res:0x0
dvisampler1: ph:  11    2   12 // charsync:111 [6 6 6] // WER:6218852   0 267978 // chansync:0 // res:0x0
dvisampler1: ph:  10    1   11 // charsync:111 [6 6 6] // WER:4507069   0 3624 // chansync:1 // res:0x0
dvisampler1: ph:   9    0   10 // charsync:111 [6 6 6] // WER:3048535   0 146 // chansync:0 // res:0x0
dvisampler1: ph:   8   -1    9 // charsync:111 [6 6 6] // WER:123146   0  11 // chansync:1 // res:1280x0
dvisampler1: ph:   7   -2    8 // charsync:111 [6 6 6] // WER:847   0   1 // chansync:1 // res:1280x0
dvisampler1: ph:   6   -3    7 // charsync:111 [6 6 6] // WER: 26   0   0 // chansync:1 // res:1280x720
dvisampler1: ph:   5   -4    6 // charsync:111 [6 6 6] // WER:  0   0   0 // chansync:1 // res:1280x720
dvisampler1: ph:   4   -3    5 // charsync:111 [6 6 6] // WER:  0   0   0 // chansync:1 // res:1280x720
dvisampler1: ph:   3   -2    4 // charsync:111 [6 6 6] // WER:  0   0   0 // chansync:1 // res:1280x720

wprintf("dvisampler0: ph:%4d %4d %4d // charsync:%d%d%d [%d %d %d] // WER:%3d %3d %3d // chansync:%d // res:%dx%d\n",

hdmi_in0
ph: d[012]
		
charsync:  data[012]_charsync_char_synced  [ data[012]_charsync_ctl_pos ]

WER: data[012]_wer_value
chansync: chansync_channels_synced
res: resdetection hres x vres
``` 
https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/hdmi_in0.c#L181

```
>debug edid output1
00 FF FF FF FF FF FF 00 3D 17 54 56 00 00 00 00 
00 19 01 03 80 14 0B 50 06 00 00 00 00 00 00 00 
00 00 00 00 00 00 01 01 01 01 01 01 01 01 01 01 
01 01 01 01 01 01 01 1D 00 BC 52 D0 1E 20 B8 28 
05 40 C8 70 00 00 00 1E 01 1D 00 72 51 D0 1E 20 
DC 28 14 00 C8 70 00 00 00 1E 00 00 00 FC 00 48 
44 4D 49 32 55 53 42 2D 32 0A 20 20 00 00 00 FD 
00 32 3C 1F 44 08 00 0A 20 20 20 20 20 20 00 51 

    for (eeprom_addr = 0 ; eeprom_addr < 128 ; eeprom_addr++) {
        b = i2c_read(&hdmi_out0_i2c, eeprom_addr == 127 && extension_number == 0 ? 0 : 1);
        wprintf("%02X ", b);

https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/firmware/hdmi_out0.c#L38-L39

```

```
>version 

hardware version info
===============================================
           DNA: 01332dbbfc5b5aa0
           MAC: d8:80:39:68:0b:42

gateware version info
===============================================
      platform: opsis
        target: hdmi2usb
      revision: 5940dcb7bbae596e70e632b46c382af724cbaf1e

firmware version info
===============================================
      platform: opsis
        target: hdmi2usb
    git commit: 5940dcb7bbae596e70e632b46c382af724cbaf1e
    git branch: master
  git describe: v0.0.4-487-g5940dcb
    git status:
    --
    --

         built: Jun  2 2019 23:16:27
        uptime: 01:03:29
-----------------------------------------------
```

# Commands:

```
Normal: 
video_matrix connect input1 output0
video_matrix connect input1 output1
video_matrix connect input1 encoder
```
```
Test Pattern everywhere: 
video_matrix connect pattern output0
video_matrix connect pattern output1
video_matrix connect pattern encoder
```
```
Resets:  (8 little buttons)
 * input0 on/off
 * input1 
 * output0 
 * output1 

 * video mode X (current state) (might be the same as something else that doesn't need to know the current state) (or maybe 11 radio buttons with mode descriptions.




