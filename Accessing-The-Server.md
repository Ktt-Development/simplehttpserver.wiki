## Accessing The Server On My Machine
When a server is started it is immediately accessible on your local address at the port the server is binded to.

**Examples:** `localhost:8080`, `127.0.0.1:8080`

This is known as a the *localhost* and is only accessible to your machine.

## Accessing The Server On My Internet Network
The server also broadcasts to all the computers on your immediate internet network and is accessible by using your machines *local ip address*. You can find out more [here](https://www.google.com/search?q=How+to+find+my+local+ip+address)

## Accessing The Server Outside My Internet Network
In order for the server to be public you must know your [public ip address](https://www.whatismyip.com/what-is-my-public-ip-address/) also known as your IPv4 Address. This is the address that others use to connect to the server. 

People outside your network can not connect unless you *port forward* the port your server is using. This process varies depending on your ISP and can often leave your network vulnerable to attackers. It is not suggested to do this unless you know what you are doing. You can learn how to port forward [here](https://www.google.com/search?q=How+to+port+forward) if you want to learn anyways.

### More: [[Multithreaded Server]]