The Home Control backend consists two parts, one called Mydevolo and one called HomeControl. To connect to this backend, you need the credentials of your [my devolo](https://www.mydevolo.com) account. The following snippet will connect to Mydevolo, ask for all gateway serial numbers attached to that account and connect to HomeControl with the first serial number found.
```python
from devolo_home_control_api.homecontrol import HomeControl
from devolo_home_control_api.mydevolo import Mydevolo

user = "username"
password = "password"

mydevolo = Mydevolo()
mydevolo.user = user
mydevolo.password = password

gateway_id = mydevolo.get_gateway_ids()[0]

homecontrol = HomeControl(gateway_id=gateway_id)
```