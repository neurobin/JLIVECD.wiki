JLiveCD runs `x-terminal-emulator` command to bring up a chroot terminal which may fail if it is not set or set to an unsupported terminal. When it fails, the terminal command falls back to `xterm`.

You can set the primary and secondary (fallback) terminal with `JLopt`

To change primary terminal, run in a host terminal:

```bash
sudo JLopt -t1 actual-terminal-command
```
To change secondary terminal, run in a host terminal:

```bash
sudo JLopt -t2 actual-terminal-command
```

Example:

```bash
sudo JLopt -t1 xfce4-terminal
```

N.B: Not all terminals are supported. If your terminal does not work, then it is not supported.