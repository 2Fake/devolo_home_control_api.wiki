## Turning on/off a metering plug
To switch a metering plug, you need to get a Mydevolo instance. We assume, that one one gateway is attached to the used account. Then you need to find the device UID of the metering plug you want to switch - in this snippet called "Light". Finally we need to find the property "binary_switch". Since the devolo Metering Plugs only have one switch, we can directly access the first list object. Now that we have all information, we can set the binary switch to either True (turn on) or False (turn off). 
```python
import logging

from devolo_home_control_api.mprm_websocket import MprmWebsocket
from devolo_home_control_api.mprm_rest import MprmRest
from devolo_home_control_api.mydevolo import Mydevolo

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s: %(message)s")

user = "username"
password = "password"

mydevolo = Mydevolo.get_instance()
mydevolo.user = user
mydevolo.password = password

gateway_id = mydevolo.gateway_ids[0]

mprm = MprmRest(gateway_id)
device_uid = mprm.get_device_uid_from_name("Light")
metering_plug = mprm.devices.get(device_uid)
switch = metering_plug.get_property("binary_switch")[0]
mprm.set_binary_switch(switch, True)
```