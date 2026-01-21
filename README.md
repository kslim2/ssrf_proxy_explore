# Reverse proxy

source: https://devopscube.com/setup-and-configure-proxy-server/

A proxy server has many use cases. it could range from personal internet access to restrict organization systems/servers to access the external world or to limit external internet access for a set of servers on the cloud.

The best way to configure a proxy server is by using the Squid proxy. It is a widely used proxy server.

In this article, we have covered the following.

- Install Squid Proxy on a Ubuntu server
- Configure the proxy server
- Configure basic proxy authentication.
- Block websites using Squid proxy
- Squid Proxy cache

# Squid proxy on Ubuntu

Squid is a high-performance, open-source caching and forwarding HTTP web proxy. It acts as an intermediary between a user (the client) and the internet (the server), managing web requests to improve speed, save bandwidth, and enforce security policies.

Squid serves two primary roles depending on where it is placed in the network:

1. Forward Proxy (Internal Network):

    - **Caching**: When a user visits a website, Squid stores a copy of the content. If another user requests the same site, Squid serves the "cached" copy locally instead of downloading it again.

    - **Traffic Control:** Organizations use it to block specific websites (e.g., social media at work) or limit bandwidth for certain users.

    - **Anonymization:** It can strip away client IP addresses to provide a layer of privacy for internal users.

2. Reverse Proxy (Web Server Front-end):

    - **Load Balancing:** It can distribute incoming traffic across multiple web servers.

    - **Acceleration:** It speeds up a web server by caching frequently requested static content (like images or CSS), reducing the actual load on the backend server.

# Step 1: Install Squid Proxy

Update the package list and install the Squid Proxy, using the following command.

```bash
sudo apt update -y
sudo apt install squid -y
```

Once the installation is completed, we need to start and enable the Squid Proxy service.

# Step 3: Start and enable the Squid server

To start and enable the service, use the following command.

```bash
sudo systemctl start squid
```

```bash
sudo systemctl enabled squid
```

Once we start the service, we need to check its status.

# Step 4: Check the status of the squid server

To check the status of the Squid proxy, use the following command.

```bash
sudo systemctl status squid
```

![](https://devopscube.com/content/images/2025/08/image-145.png)

The output ensures that the Squid Proxy is running without any issues, so we can configure the settings.

# Configure Proxy Server

All the configurations for the squid server are present in `/etc/squid/squid`.conf file.

Before modifying the squid.conf, take the backup of the configuration file using the following commands

```bash
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.backup 
```

```bash
sudo chmod a-w /etc/squid/squid.conf.backup
```

But the recommended method is to create a custom configuration file for the custom settings.

# Step 1: Create a Custom Configuration File


To create a custom config file, Squid provides a directory /etc/squid/conf.d.

We need to create a file with the .conf extension in this directory.

```bash
sudo touch /etc/squid/conf.d/custom.conf
```

Change the ownership of the directory as `proxy` and set the required permissions.

```bash
sudo chmod proxy:proxy /etc/squid/conf.d
```

```bash
sudo chmod 755 /etc/squid/conf.d
```

Now, wecan add the required configurations inside the file.

# Step 2: Configure Proxy sources to access the Internet

To modify the configuration, open the configuration file.

```bash
sudo vim /etc/squid/conf.d/custom.conf
```

First, you need to configure the sources from which the Squid proxy should accept connections.

For example, you might need to access this proxy server only from your home network or from specific CIDR ranges.

You can add a source IP range with an ACL using the following format. Here, I am giving my private CIDR range as the source.

Once you have added the configuration, save and exit the file.

# Step 2: Test proxy server connectivity

Now, we can test how we can access a website over the proxy.

To test, use the following command.

```bash
curl -x http://<squid-proxy-server-IP>:3128 -I http://google.com
```

example:

The system local machine IP address is `http://172.30.183.154`.

```bash
curl -x http://172.30.183.154:3128 -I http://google.com
```

![](https://devopscube.com/content/images/2025/08/image-179.png)

In the nextsection, we can configure the Squid proxy authentication.

# Configure proxy authentication

Along with access ACL's, you can add basic authentication to your proxy server for extra security.

Follow the steos given below for setting up a basic auth for the squid proxy server.

# Step 1: install httpd-tools

We need to install the `htpasswd`utility to setup a basic authentication for Squid proxy.

```bash
sudo apt install apache2-utils -y
```

# Step 2: Create a passwd file and make squid as the file owner

The password file will stored the encrypted user credentials, such as username and password.

Also, setting up the ownership as the user `proxy`.

```bash
sudo touch /etc/squid/passwd
```

```bash
sudo chown proxy /etc/squid/passwd
```

# Step 3: Add `pxuser` to the password file using `htpasswd` utility

Now, we need to create a username and password so that it will be used for all connections through this proxy.

```bash
sudo htpasswd /etc/squid/passwd pxuser
```

It will prompt for a custom password. Enter a strong password you need.

![](https://devopscube.com/content/images/size/w1000/2025/08/image-180.png)

Now, we need to add this authentication details on the Squid configuration file.

# Step 4: Add the authentication settings on the config file

Open the configuration file.

```bash
sudo vi /etc/squid/conf.d/custom.conf
```

Add the following to the config file and save it.

```conf
acl localnet src 172.31.0.0/16

# authentication parameters
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm Squid Basic Authentication
auth_param basic credentialsttl 2 hours

# define ACLs
acl auth_users proxy_auth REQUIRED

# allow authenticated users (for non-blocked sites)
http_access allow auth_users
http_access allow localnet

# deny all others
http_access deny all
```

@note In Squid, the configuration rules will be applied in order. So if you want to allow something, add it before the deny all rule.

Use the following command to see whether the syntax is correct.

```bash
sudo squid -k parse
```

Now, restart the Squid service.

```bash
sudo systemctl restart squid
```

# Step 5: Test Squid proxy authentication

Now, we can test the connection witht the authentication.

```bash
curl -x http://<squid-proxy-server-IP>:3128 --proxy-user pxuser:admin
```

In this example, the system IP address is `172.30.183.154`. Thus:

```bash
curl -x http://172.30.183.154:3128 --proxy-user pxuser:admin
```

But if you are trying to access without the authentication credentials, you will see the following error.

![](https://devopscube.com/content/images/size/w1000/2025/08/image-181.png)

This how we set the basic authentication on the Squid proxy. In the next section, we will configure to block websites.

# Blocking website using Squid Proxy

Another great use of the proxy server is restricting the website access. Follow the steps below for creating a block list.

# Step 1: Adding websites on the block list

Open a `.acl` file in the `/etc/squid` directory to add the websites we want to block access.

```bash
sudo vi /etc/squid/proxy-block-list.acl
```

Now, we can add the list of websites.

```.conf
facebook.com
twitter.com
instagram.com
```

Once our blocklist is ready, we need to add this on the Squid config so Squid knows which website access should block.

# Step 2: Adding ACL list in config file

Open the custom Squid config and add the following configuration at the very beginning of the file.

```.config
acl bad_urls dstdomain "/etc/squid/proxy-block-list.acl"
http_access deny bad_urls
```

so your final config looks like the following

```.conf
acl bad_urls dstdomain "/etc/squid/proxy-block-list.acl"
http_access deny bad_urls

acl localnet src 172.30.0.0/16

# authentication parameters

auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm "Squid Basic Authentication"
auth_param basic credentialsttl 2 hours

# define acls
acl auth_users proxy_auth REQUIRED

# allow authenticated users (for non-blocked sites)
http_access allow auth_users
http_access allow localnet

# deny all others
http_access deny all
```

Now, you should restart the Squid service

```bash
sudo systemctl restart squid
```

# Step 3: Test Squid proxy blocked websites

Now if you try to access the websites that are in the block list, you will get a 403 error as shown below.

```bash
curl -x http://172.31.39.172:3128 --proxy-user pxuser:admin -I http://facebook.com

HTTP/1.1 403 Forbidden
```

In the next section, we can configure the cache configuration on the Squid proxy.

# Cache, performance tuning and logs on Squid proxy

The caching feature in Squid proxy stores frequently accessed web content locally.

When we access the same web content again, Squid will initially check the local cache, and if it is valid, it will show us the page from the local cache.

The caching can reduce server load and latency.

# Step 1: Add the cache configuration

Open the Squid configuration file.

```bash
sudo vi /etc/squid/conf.d/custom.conf
```

Add the following cache configurations on the custom config file.

```.conf
# allow caching of all allowed content
cache allow all

# memory and disk settings
cache_mem 512 MB
maximum_object_size_in_memory 512 KB
maximum_object_size 1024 MB
cache_dir ufs /var/spool/squid 10000 16 256

# memory and disk cache replacement policies
memory_replacement_policy heal GDSF
cache_replacement_policy heal LFUDA

# static content - cache aggressively
refersh_pattern -i \.(gif|png|jpg|jpeg|ico|webp)$ 10080 90% 43200 override-expire ignore-reload
refresh_pattern -i \.(css|js)$ 1440 90% 10080 override-expire
refresh_pattern -i \.(html|htm)$ 1440 50% 10080

# specific domains
refresh_pattern ^http://.*\.google\.com/ 1440 80% 10080

# protocol patterns
refresh_pattern ^ftp: 1440 20% 10080
refresh_pattern ^https:// 1440 70% 10080
refresh_pattern ^http:// 1440 70% 10080

# default catch-all (must be last)
refresh_pattern . 0 20% 4320
```

The above configuration, stores the images, CSS, JS and some HTML on in memory to speed up the browsing.

Also, will keep some other useful files in memory and on the disk.

# Step 2: Performance tuning

For the performance tuning, you can use the following parameters.

```.conf
workers 1
client_lifetime 1 day

# connection management
client_persistent_connections on
server_persistent_connections on
half_closed_clients off

# more conversative timeout settings
connect_timeout 60 seconds
request_timeout 3 minutes
persistent_request_timeout 1 minute
read_timeout 3 minutes
write_timeout 3 minutes

# add connection limits
client_db off
maximum_single_addr_tries 3
```

The above configuration defines the number of workers for traffic and open connection limits as well as timeouts.

# Step 3: Log configuration

For the log configuration, use the following parameters.

```.conf
access_log /var/log/squid/access.log combined
cache_log /var/log/squid/cache.log
logfile_rotate 10

# enable cache status in logs
log_mime_hdrs off
strip_query_terms off
```

The above configuration will logs all the client requests, cache logs and log rotation settings.

Once you add all the configurations, the config file looks like the following.

```.config
# === BLOCKED URLS ====
acl bad_urls dstdomain "/etc/squid/proxy-black-list.acl"
http_access deny bad_urls

# === INTERNET NETWORK ===
acl localnet src 172.31.0.0/16

# === AUTHENTICATION SETTINGS ===
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm "Squid Basic Authentication"
auth_param basic credentialsttl 2 hours

# ===  AUTHENTICATED USERS ===
acl auth_users proxy_auth REQUIRED

# === CACHE BEHAVIOR ===
# allow caching of all allowed content
cache allow all

# memory and disk settings
cache_mem 512 MB
maximum_object_size_in_memory 512 KB
maximum_object_size 1024 MB
cache_dir ufs /var/spool/squid 10000 16 256

# cache replacement policies
memory_replacement_policy heap GDSF
cache_replacement_policy heap LFUDA

# === REFRESH PATTERNS ===
# static content - cache aggressively
refresh_pattern -i \.(gif|png|jpg|jpeg|ico|webp)$ 10080 90% 43200 override-expire ignore-reload
refresh_pattern -i \.(css|js)$ 1440 90% 10080 override-expire
refresh_pattern -i \.(html|htm)$ 1440 50% 10080

# specific domains
refresh_pattern ^http://.*\.google\.com/ 1440 80% 10080

# protocol patterns
refresh_pattern ^ftp: 1440 20% 10080
refresh_pattern ^https:// 1440 70% 10080
refresh_pattern ^http:// 1440 70% 10080

# default catch-all (must be last)
refresh_pattern . 0 20% 4320

# === PERFORMANCE TUNING ===
# use single worker stability
workers 1
client_lifetime 1 day

# connection management
client_persistent_connections on
server_persistent_connections on
half_closed_clients off

# conservative timeout settings
connect_timeout 60 seconds
request_timeout 3 minutes
persistent_request_timeout 1 minute
read_timeout 3 minutes
write_timeout 3 minutes

# connection limits
client_db off
maximum_single_addr_tries 3

# === LOGGING ===
access_log /var/log/squid/access.log combined
cache_log /var/log/squid/cache.log
logfile_rotate 10

# log settings
log_mime_hdrs off
strip_query_terms off

# === ACCESS CONTROL ===
# allow authenticated users (not blocked by bad_urls)
http_access allow auth_users

# allow local network
http_access allow localnet

# deny all others
http_access deny all
```

Now, we can check our configurations, we need to initialize to create the cache directories.

# Step 4: initialize cache directories.

First, stop the squid proxy services.

```bash
sudo systemctl stop squid
```

Follow the command to create cache directories.

```bash
sudo squid -z
```

# Step 5: Start the Squid server and check the status

Once the cache directories are created, we need to again start the service and check the status.

```bash
sudo systemctl start squid
sudo systemctl status squid
```

Now, our configurations are ready so we can test the cache.

# Step 6: Test squid proxy cache.

Check the cache directory to ensure whether it is storing the cache or not.

```bash
ls -la /var/spool/squid
```

You can see the following output of the cache.

![](https://devopscube.com/content/images/2025/08/image-201.png)

To test the caching, we need to access any of the non blocked website.

```bash
curl -x http://<squid-proxy-server-IP>:3128 --proxy-user pxuser:admin
```

When you access a website for the first time, Squid will save the cache of the websote. Next time, you try to access, Squid load the website from the cache so the response time will be reduced.

![](https://devopscube.com/content/images/2025/08/image-198.png)

This we can even identify from the access log as well

```bash
sudo tail /var/log/squid/access.log
```

![](https://devopscube.com/content/images/2025/08/image-199.png)

- **TCP_MISSLHIER_DIRECT** means that this URL has been requested for the first time.
- **TCP_MEM_HTI:HIER_NONE** means that the request is served from the memory cache.

let check the performance difference before and after the cache.

```bash
time curl -x http://<squid-proxy-server-IP>:3128 --proxy-user pxuser:admin -I http://httpbin.org/image/jpeg -o /dev/null
```

![](https://devopscube.com/content/images/2025/08/image-200.png)

The output clearly shows that in the second time it took very less time then the first time and is because of the cache.