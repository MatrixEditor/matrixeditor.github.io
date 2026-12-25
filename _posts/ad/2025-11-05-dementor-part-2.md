---
title: Dementor Part 2 - Architecture
author: me
date: 2025-11-05 00:00:00
categories: ["Active Directory", "Tools", "Dementor"]
tags: [":ad", "protocols", "tool"]
render_with_liquid: false
description: The core architecture behind Dementor explained.
image:
    path: /assets/img/posts/ad/2025-11-05-dementor-logo-p2.jpg
mermaid: true
---

# **Dementor**{: .dm-title-gradient}'s Architecture
{: data-toc-skip='' }

I know, I know, more text. But trust me (bro),
understanding the architecture first will make everything else a lot easier
to follow once we start using it.

I will try to keep it as short as possible (*page shows only four minutes, that*
*should be short enough*).

## Core Components

The core architecture of Dementor is built on top of five primary components:

1. Database (`DementorDB`)
2. Logging System
3. Configuration
4. Protocol Servers
5. Protocol Extensions

Each of these components plays a distinct role in how *Dementor* operates.
```mermaid
architecture-beta
    group api[Components in a diagram saying absolutely nothing]

    service db(database)[Database] in api
    service logger(disk)[Logging] in api
    service server(server)[Protocol Servers] in api
    service ext(server)[Protocol Extensions] in api
    service config(disk)[Configuration] in api
```

More important terms:

- Every Dementor session uses a global configuration (`SessionConfig`) and
- a **workspace directory**, which is where the database and log files are stored. The default location is: `~/.dementor/`{: .file-path }.

### Database

The database (`DementorDB`) stores all captured credentials and host-related information. The configuration allows you to define both the database engine and the storage location. By default, Dementor uses a local SQLite database named `Dementor.db` in the workspace directory.

At the time of writing, the database schema consists of three tables:

- `credentials`: Contains all captured credentials or hashes.
- `hosts`: Stores all identified hosts, including multicast and direct connections.
- `extras`: (Experimental) Stores additional metadata about hosts, such as user agents used when connecting to HTTP servers.

Dementor supports all databases compatible with [*SQLAlchemy*](https://docs.sqlalchemy.org/). While SQLite is the default, switching to another database is as simple as providing a SQLAlchemy connection URL in the configuration.
For example, to use MySQL, your configuration (`Dementor.toml`{: .file-path }) would look like this:

```toml
[DB]
# The Python package 'pymysql' must be installed before running Dementor
Url = "mysql+pymysql://<user>:<password>@<host>:3306/<database-name>"
```
{: file-path="Dementor.toml" }

Next time you launch *Dementor*, it’ll show a message confirming the new setup:

![new-db](/assets/img/posts/ad/2025-11-05-dementor-mysql-db.jpg){: .w-90 .rounded-10 w='1212' h='668' .shadow .img-border }
*Custom database connection*

> *Dementor* does not include other database drivers by default. You’ll need to install the necessary Python package manually.
{: .prompt-info }

---

### Logging System

*One does not simply "log" to the terminal*. I've got three logging layers for you:

- Traditional file-based log:
    When enabled (`Log.Enabled`, took me a long time but since v1.0.0.dev25 its active by default), all terminal log messages are also written to a file.
    The log file will always contain DEBUG messages.
- *Log streams*:
    Like a filter for certain events (e.g. hash capture, new host)
- UI log:
    Live log (nothing new). Since v1.0.0.dev21 using the almighty prompt-toolkit, an interactive shell can be enabled (`-F`).

    ![Interface](/assets/img/posts/ad/2025-11-05-dementor-interface.jpg){: .w-90 .rounded-10 w='1212' h='668' .shadow .img-border }
    *Dementor's default console interface*


---

### Configuration

The configuration in *Dementor* is written in TOML. If you want a complete reference (online), see [Dementor - Configuration Reference](https://matrixeditor.github.io/dementor/config/index.html). Otherwise, see the standard [Dementor.toml](https://github.com/MatrixEditor/dementor/blob/master/dementor/assets/Dementor.toml).

Configs are loaded in layers, and each one overrides the previous:

1. **Default configuration**: [Dementor.toml](https://github.com/MatrixEditor/dementor/blob/master/dementor/assets/Dementor.toml)
2. **User configuration**: `Dementor.toml` in the `~/.dementor/` directory / workspace directory.
3. **Custom configuration**: via the CLI using `-c` or `--config`.
4. **Command-line options**: Any configuration values passed directly through CLI (`--option`).

---

### Protocol Servers

Each supported protocol within *Dementor* can define one or more **protocol servers**.

For example, the SMB module may include separate servers for SMBv1 and SMBv2, while the HTTP module could offer different authentication mechanisms.

---

### Protocol Extensions

Yes, you can extend it with your own protocols.

Each protocol extension is just a Python module that defines a few specific functions *Dementor*{: .dm-title-gradient} knows how to call.
That’s it. Drop it in the right folder, and it becomes part of the tool.

#### Required and Optional Functions

Custom protocol modules can define the following functions:

```python
# exported global that points to all protocol classes in your
# custom module
__proto__ = ["MyProtoClass" ]

# your protocol configuration (for the Dementor.toml file)
class MyProtoConfig(TomlConfig): ...

class MyProtoClass(BaseProtocolModule[MyProtoConfig]):
    name = "..."
    config_ty = MyProtoConfig
    # ... additional attributes ...

    @override
    def create_server_thread(self, session: SessionConfig, server_config: MyProtoConfig) -> Thread:
        """
        Here’s where you create your server thread object for this
        protocol. Don’t start them yourself - they are automatically
        managed.
        """
        # make sure to return a ServerThread object
```

#### Module Discovery

To enable a custom protocol, place its Python module in one of the following locations:

* A directory listed under the `Dementor.ExtraModules` setting in your configuration file.
* The `~/.dementor/protocols` directory on your host.
* or just use `-O ExtraModules=["<path/to/module.py>"]`.

Once it’s there, Dementor will automatically detect it and load it on startup.

---

Thats it - wasn't much, right? The next post will finally show some real examples.