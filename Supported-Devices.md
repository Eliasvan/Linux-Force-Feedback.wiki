## Legend

### Effect Type Support

Full support means support for all effects the device is capable of producing in a decent manner,
this is indicated with the following completion symbol:

![Full support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-4.png "Full support")

For example, rumble-only devices don't have to advertise the `CONSTANT` force effect type because they are physically not able to produce this effect.
Nevertheless, if the driver implements the `RUMBLE` effect type, the device will be listed here as having full support.

In some other cases, it may happen that a device doesn't support a particular effect type in hardware, but that it is possible to emulate this effect in a decent manner using other effects.
In this case the device can only be listed as having full support when the emulation has been implemented in the driver.
For example, emulating a `PERIODIC` force effect using a sequence of `CONSTANT` force effects.


### Effect Status Feedback

Symbol:

![Effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-0.png "Effect status feedback")

When support is available, events such as `FF_STATUS_STOPPED` and `FF_STATUS_PLAYING` are sent by the driver to the user to notify effect slot status changes.


### Rate Limiting

Symbol:

![Rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-0.png "Rate limiting")

When support is available, applications shouldn't be able to overflow the device with data,
and thus the latency between the application's request and the device's physical response should remain about the same at all times.
Learn more [here](https://github.com/Eliasvan/Linux-Force-Feedback/tree/master/tools/RateLimiting).


## List of Supported Devices

Note: feel free to add new devices / information to this list.
Where possible, order devices from good to poor support from top to bottom row.

|  Device  |  Kernel version  |  Driver name  |  Effect type support &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  |  Effect status feedback  |  Rate limiting  |
|----------|:----------------:|:-------------:|:---------------------:|:------------------------:|:---------------:|
|  Logitech G920 Driving Force Racing Wheel  |  [4.6](https://github.com/torvalds/linux/commit/ff21a635dd1a9c6ca378847160897649cdbbfae4) <sup name="a_G920-modeswitch">[1](#f_G920-modeswitch)</sup>  |  logitech-hidpp  |  ![Full support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-4.png "Full support")  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback") <br/><sup name="a_G920-effstat">[2](#f_G920-effstat)</sup>  |  ![No rate limiting...](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-3.png "No rate limiting...") <br/><sup name="a_G920-ratelimit">[3](#f_G920-ratelimit)</sup>  |
|  Logitech G29 Racing Wheel <br/><sup name="a_G29-PS3">[4](#f_G29-PS3)</sup>  |  [4.4](https://github.com/torvalds/linux/commit/29fae1c85166ef525b8b6518e749295e0c9d1e20)  |  hid-lg4ff  |  ![Intermediate support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-3.png "Intermediate support") <br/><sup name="a_hid-lg4ff">[5](#f_hid-lg4ff)</sup>  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback")  |  ![No rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-1.png "No rate limiting")  |
|  Logitech Driving Force / Formula EX <br/><br/> Logitech MOMO Racing <br/><br/> Logitech MOMO Force Wheel <br/><br/> Logitech Driving Force Pro <br/><br/> Logitech Driving Force GT <br/><br/> Logitech Speed Force Wireless <br/><br/> Logitech G25 Racing Wheel <br/><br/> Logitech G27 Racing Wheel  |  [3.14](https://github.com/torvalds/linux/commit/6b5625b2af30de6ff73402ad070dd21592681821)  |  hid-lg4ff  |  ![Intermediate support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-3.png "Intermediate support") <br/><sup name="a_hid-lg4ff">[5](#f_hid-lg4ff)</sup>  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback")  |  ![No rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-1.png "No rate limiting")  |
|  Logitech WingMan RumblePad <br/><br/> Logitech Cordless RumblePad 2 <br/><br/> Logitech Formula Vibration Feedback Wheel  |  [3.13](https://github.com/torvalds/linux/commit/bd04363d3990c0727b7512a79a08c68436878bb0)  |  hid-lg2ff  |  ![Good support ...](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-3.png "Good support...") <br/><sup name="a_hid-lg2ff">[6](#f_hid-lg2ff)</sup>  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback")  |  ![No rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-1.png "No rate limiting")  |
|  Logitech Cordless RumblePad <br/><br/> Logitech Cordless RumblePad 2(2) <br/><br/> Logitech Wingman Force 3D Joystick <br/><br/> Logitech Force 3D Pro Joystick <br/><br/> Logitech WingMan Formula Force GP  |  [2.6.32](https://github.com/torvalds/linux/commit/fd30ea8c871552ddd6a5e1c0886de8fef4df53bc)  |  hid-lgff  |  ![Intermediate support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-2.png "Intermediate support") <br/><sup name="a_hid-lgff">[7](#f_hid-lgff)</sup>  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback")  |  ![No rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-1.png "No rate limiting")  |
|  Logitech G940 Flight System  |  [2.6.34](https://github.com/torvalds/linux/commit/74f292ca8c7a2b9370f80d97a49e48174f4c7635)  |  hid-lg3ff  |  ![Minimal support](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-1.png "Minimal support") <br/><sup name="a_hid-lg3ff">[8](#f_hid-lg3ff)</sup>  |  ![No effect status feedback](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/EffectStatus-1.png "No effect status feedback")  |  ![No rate limiting](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Features/Symbols/RateLimiting-1.png "No rate limiting")  |
|  *  |  *  |  *  |  *  |  *  |  *  |

TODO


### Comments

<b name="f_G920-modeswitch">1</b> Additionally, version 2.4.0 of [USB_ModeSwitch](http://www.draisberghof.de/usb_modeswitch/#download) with usb-modeswitch-data package version 2016-06-12 or higher is needed,
or at least version 2.3.0 with [this patch](http://www.draisberghof.de/usb_modeswitch/bb/viewtopic.php?f=2&t=2510). [↑](#a_G920-modeswitch)

<b name="f_G920-effstat">2</b> The `x8123.0 forceHasFinished` notification (see [here](https://opensource.logitech.com/opensource/images/c/ce/Logitech_Force_Feedback_Protocol_V1.5.pdf)) is not handled yet. [↑](#a_G920-effstat)

<b name="f_G920-ratelimit">3</b> A start has been made for implementing rate limiting: requests are put into a work queue. When the queue grows too large a warning is logged, but no corrective action is taken yet. [↑](#a_G920-ratelimit)

<b name="f_G29-PS3">4</b> Always switch the PS3/PS4 switch to PS3 (this will not cause feature loss). [↑](#a_G29-PS3)

<b name="f_hid-lg4ff">5</b> `AUTOCENTER`, `CONSTANT` force effect type, full and adjustable axis range and LEDs are supported. `RAMP`, `PERIODIC`, or `CONDITION` force effects are not yet supported. [↑](#a_hid-lg4ff)

<b name="f_hid-lg2ff">6</b> Good `RUMBLE` effect type support. Note however that some games may try to send a `CONSTANT` force effect and expect the device to rumble, of course that's not possible. No Schmitt trigger behaviour is implemented to bring the device in resonance prior to playing small rumble effects though. [↑](#a_hid-lg2ff)

<b name="f_hid-lgff">7</b> `AUTOCENTER` and 2D `CONSTANT` force effect type are supported. `RAMP`, `PERIODIC`, or `CONDITION` force effects are not yet supported. [↑](#a_hid-lgff)

<b name="f_hid-lg3ff">8</b> Minimal (fixed magnitude) `AUTOCENTER` and 2D `CONSTANT` force effect type support. [↑](#a_hid-lg3ff)
