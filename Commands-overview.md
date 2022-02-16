First, follow installation instructions in [README](https://github.com/Streamer272/ipctl#installation)

## Available commands
|  Command  |        Description        |
|:---------:|:-------------------------:|
| `version` | Show the version and exit |
| `ip`      | Show current ip           |
| `listen`  | Listen for IP change      |
| `update`  | Update DNS' records       |
| `config`  | Manage `ipctl` config     |
| `service` | Manage `ipctl` service    |

For those of you who are wondering, "Why should I run `ipctl update` when I can just do `bash $HOME/change-ip.bash`?". Well, `ipctl update` fetches the current IP and saves it to env as `$IP`.

### Config subcommands
| Subcommand |        Description        |
|:----------:|:-------------------------:|
| ``         | Show config file path     |
| `init`     | Initialize config         |

### Service subcommands
|  Subcommand   |            Description             |
|:-------------:|:----------------------------------:|
| ``            | Show service file path             |
| `-x <COMMAND> | Execute <COMMAND> with `systemctl` |
| `init`        | Initialize service                 |

Here, `ipctl -x status` isn't neccessary and can be replaced with `systemctl status ipctl`, except `ipctl -x logs` which executes `journalctl -u ipctl`.