## Adding a server

Adding a server in the puck configuration file is a piece of cake! As shown in the homepage all the servers go under the `server` key, so you would add server like this:

```yaml
servers:
  - name: Server1
  - name: Server2
  - name: Server3
```

### Server configuration

Every server has 5 required configuration options and two optional. Here is the table of available configuration options:

| Name         | Description                                       | Type      | Required |
| ------------ | ------------------------------------------------- | --------- | -------- |
| `name`       | Name of the server you can put whatever you want. | `string`  | yes      |
| `hostname`   | IP or hostname of the server.                     | `string`  | yes      |
| `username`   | Username for ssh.                                 | `string`  | yes      |
| `password`   | Password used for ssh and for sudo.               | `string`  | yes      |
| `privateKey` | Private key path to use for ssh.                  | `string`  | no       |
| `noSudo`     | Don't use sudo to run the commands.               | `boolean` | no       |

So let's add a server!

```yaml
servers:
  - name: raspberrypi4
    hostname: raspberrypi4.local
    username: steve
    password: MyAwesomeServer1!!
    privateKey: /home/steve/.ssh/id_rsa
    noSudo: true
```