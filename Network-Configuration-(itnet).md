This page summarizes how `/etc/itnetdev` is parsed by `itnet_daemon`
(`read_itnet_dev()` in `cmd/itnet/daemon/itnet_daemon/itnet_daemon.c`).
Use `man itnetdev` for the official description (if available).

## Tokenization

The parser uses `strtok()` with delimiters that include spaces, tabs
and commas. This means:

- Spaces and tabs are equivalent.
- Multiple spaces/tabs are fine.
- Commas are optional separators in most contexts.

Examples that parse the same:

```text
mask=255.255.255.0 192.168.0.0 gateway=192.168.0.1
mask=255.255.255.0,192.168.0.0,gateway=192.168.0.1
mask=255.255.255.0	192.168.0.0	gateway=192.168.0.1
```

## Line types (match order)

For each non-empty, non-comment line:

1. Host table entry (first token starts with a digit)
2. `name_server ...`
3. `mask=...`
4. `netmask=...`
5. Device line (anything else)

## Host table entries

If a line starts with an IP address, it is treated as:

```text
<ip> <name> [<name> ...]
```

Example:

```text
192.168.0.10 router gw
```

Note: the first host entry is forced to `MY_IP_ADDR` (local host), even
if you specify a different IP on that first line.

## DNS servers

Syntax:

```text
name_server <ip> [<ip> ...]
```

Example:

```text
name_server 192.168.0.1 8.8.8.8
```

## Device lines (interface configuration)

A device line starts with a device path (e.g. `/dev/rtl0`).

After the device name, the daemon calls `proc_options()`:

- For Ethernet devices: there are no options; the next token is read.
- For serial/PPP devices: options are parsed before the address. Supported
  options include `clocal`, `-clocal`, `fifo=<n>`, `ppp=vj|novj`, and a
  baud rate from the internal speed table. The first token that is not
  recognized as an option is returned as the next field.

That returned token is then interpreted as:

- `dhcp` to enable DHCP, or
- a static IPv4 address.

Examples:

```text
/dev/rtl0 dhcp
/dev/rtl0 192.168.0.50
```

Route lines that follow apply to the most recently declared device.

## Routes with explicit network and optional gateway: `mask=...`

Syntax:

```text
mask=<mask> <net> [gateway=<gw>]
```

Examples:

```text
mask=255.255.255.0 192.168.0.0 gateway=192.168.0.1
mask=255.255.255.0 192.168.0.0
```

Parentheses are tolerated only for `mask=` lines:

```text
mask=(255.255.255.0 192.168.0.0 gateway=192.168.0.1)
```

Notes:

- `gateway` must be in the form `gateway=<ip>` (no spaces around `=`).
- These lines are ignored if no device was defined previously.

## Routes derived from interface address: `netmask=... [default]`

Syntax:

```text
netmask=<mask> [default]
```

Example:

```text
netmask=255.255.255.0
```

If `default` is present, a default route is created with gateway
computed as:

```text
gateway = (my_ip & netmask) + 1
```

Example:

```text
netmask=255.255.255.0 default
```

Note: parentheses are not supported for `netmask=` lines.

## Minimal examples

Static IP with explicit gateway:

```text
/dev/rtl0 192.168.0.50
mask=255.255.255.0 192.168.0.0 gateway=192.168.0.1
name_server 192.168.0.1
```

Static IP with implicit default gateway (`network + 1`):

```text
/dev/rtl0 192.168.0.50
netmask=255.255.255.0 default
name_server 192.168.0.1
```

DHCP (syntax only; behavior under investigation):

```text
/dev/rtl0 dhcp
name_server 192.168.0.1
```
