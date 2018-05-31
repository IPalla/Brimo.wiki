# **BRIMO PROGRAMMERS MANUAL**

## API DESCRIPTION AND CONFIGURATION

As devices-server connection is not secured anymore it should be done on local networks, allowing devices to communicate with server without keys. That means that devices should be on the same sub-network than the hub.

So, if we want to see our interface from outside of our network we won't be able. That makes no sense, but for security reasons (devices update their info with POSTS and PUTS without security) our server should not be visible from outside. The solution I found is to create two different webservices: one for devices-communication and other one for users-communication, with the possibility of communicate with our user-webservice from outside our local network.

WEBSERVICE 1: local network only, port 8080. Devices-communication.
WEBSERVICE 2: local/global network, port 8090. Users-communication.

So if we want to see our devices information or send them commands, we make it through WEBSERVICE2, and if we want to access this webservice from outside we just have to set an static IP to our hub and route our selected router ports to our hub's static IP port.

For example:

**HUB**, static local IP: 192.168.1.40

**PUBLIC_IP**: 150.11.2.33

We should route our public 150.11.2.33:selected_ports to 192.168.1.40:8090, and then we can access from outside our local network by http://150.11.2.33:PORTS


### WEBSERVICE 1: Devices-communication

| METHOD | ENDPOINT    | DESCRIPTION                                       |
|--------|-------------|---------------------------------------------------|
| POST   | /devices    | Register a new device and returns its assigned ID |
| PUT    | /device/:id | Updates the device information                    |

### WEBSERVICE 2: Users-communication

| METHOD | ENDPOINT    | DESCRIPTION                                                 | SECURED |
|--------|-------------|-------------------------------------------------------------|---------|
| GET    | /devices    | Returns the devices list and their information.             | YES     |
| PUT    | /device/:id | Edit device name or location.                               | YES     |
| DELETE | /device/:id | Removes a device from the database.                         | YES     |
| POST   | /login      | Login method, returns encrypted token if user login is OK.  | NO      |


## DEVICES-SERVER COMMUNICATION

### Device registration

The first time a device is connected it should make a POST request to the server (localhost:8080/devices) and wait for server's response with its unique id.
This POST request should have a JSON object as body:


	{

	"name" : "device_name",

	"freq" : "33",
	
	"commands": "YYYN",
	
	"IP": "192.168.1.22"
	}


**name**: the device name
**freq**: the frequency the device updates its information indicated on seconds.

**commands**:
	1. commands[0] indicates if the device accepts YES / NO commands. 
	2. commands[1] indicates if the device accepts ON / OFF commands.
	3. commands[2] indicates if the device accepts plaint_text commands.
	4. commands[3] inidcates if the device is a camera.
**IP**: the device IP, it's important when the device accepts commands or its a camera.

If registration is OK the server will return a 201 RESOURCE CREATED response with JSON body { "id": unique_id }

### Device information update

When the server wants to update its information it just have to send a PUT request  (localhost:8080/device/id) with body:

`{
	"info": "its information"
}`

Server will return a 200 OK status response if everything is OK or an error CODE depending on the failure.
If the device does not update its information after the indicated frequency after the last update it is marked as OFFLINE.