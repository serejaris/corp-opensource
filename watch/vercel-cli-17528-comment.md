Another occurrence on macOS, with a side effect not mentioned in this thread yet: while looping, the process **exhausted the machine's ephemeral ports** and took down networking for every other process.

**Environment:** Vercel CLI 54.0.0 (Homebrew global install), Node v24.1.0, macOS 15.7.1 (Darwin 24.6.0, arm64). Command run by a coding agent: `vercel logs --help`, parent process already gone.

**What happened.** The process lived ~5–6 minutes. At the time it was killed it held **15,683 TCP sockets in `CLOSE_WAIT`**:

| Remote | Sockets |
|---|---|
| `64.239.109.65:443` | 13,788 |
| `64.239.123.1:443` (`telemetry.vercel.com`) | 1,895 |

That filled the macOS ephemeral range (49152–65535), so every outgoing connection on the machine failed with `connect: can't assign requested address`. After the process was killed, `CLOSE_WAIT` dropped to 0 and networking recovered.

**Repro of the loop** (54.0.0 and 65.2.0, macOS):

```sh
vercel logs --help 2>&1 | true
```

- 54.0.0: ~115% CPU, RSS 0.3 → 1.2 GB, aborts after ~60 s. Stack sample: `TriggerUncaughtException` → `PrepareStackTraceCallback`, same loop as above.
- 65.2.0 (native binary): same, 110% CPU and 722 MB RSS after 6 s.
- Plain `vercel logs --help` with stderr to a file exits in ~1 s with no network activity.

In this minimal repro the pipe is already closed at the first stderr write, before `client` exists, so `reportError` → `getScope(undefined)` fails without touching the network and I see 0 sockets. My guess for the socket leak (not confirmed): when stderr breaks after an authenticated `client` exists, each iteration of the loop goes through `reportError` → `getScope` → `getUser` / `getTeamById` (plus telemetry), opening new HTTPS connections that are never closed. At hundreds of iterations per second, that's enough to drain the port range in minutes.

Side note for agent environments: with `CLAUDECODE=1` the CLI writes `<claude-code-hint …>` to stderr at startup, so a broken stderr pipe hits the loop on the very first write.

So besides the OOM abort, the missing guard here can make the whole host lose network until the process is killed. #17561 (exit cleanly when stderr closes) would cover both.
