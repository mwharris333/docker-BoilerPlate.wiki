ERROR:

<code>
An error occurred trying to connect: Post https://192.168.xx.xxx:2376/v1.19/containers/create: x509: certificate is valid for 127.0.0.1, 10.0.2.15, not 192.168.xx.xxx
</code>

SOLUTION:

<code>boot2docker delete</code>

<code>boot2docker init</code>

<code>boot2docker start</code>

<code>boot2docker shellinit</code>

<code>docker run hello-world</code>