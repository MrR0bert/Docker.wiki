Cloudflare has a free DNS server...much like Google DNS (8.8.8.8). This service is available through 1.1.1.1 and 1.0.0.1 (more info: https://1.1.1.1/dns/)

After setting this up in my infrastructure, Docker started doing funny stuff. While pulling an image from registry-1.docker.io, I got all kinds of timeouts.

It seems that the DNS name registry-1.docker.io resolves to a different IP on the Cloudflare service than on the Google DNS.

I was able to fix this easily by changing the DNS used by the Docker Daemon.

## Through the GUI
Right click the Docker icon, open Settings. Under Network, set a static DNS to something else then 1.1.1.1

## Through a Daemon config file
There is a DNS entry in the Docker Daemon config file. More info: https://docs.docker.com/engine/reference/commandline/dockerd/#daemon-configuration-file