# Sample memory images for four Volatility 3 entries

Linux memory images that go with four entries to the 2026 Volatility Plugin Contest. The files are attached to
[this repository's release](https://github.com/kimbolt1109/volatility-2026-samples/releases/tag/samples-v1).

| File | Bytes | Entry |
|---|---|---|
| `linux-swap-recovery-samples.tar` | 535,992,320 | SwapBack: recovery of swapped-out pages |
| `jvm-memory-shells-samples.tar` | 649,164,800 | JVM forensics |
| `linux-callbacks-samples.tar` | 84,992,000 | `linux.callbacks` and `linux.timers` |
| `linux-terminals-samples.tar` | 144,209,920 | `linux.terminals` |

Check a download against [`SHA256SUMS`](SHA256SUMS) with `sha256sum -c SHA256SUMS`, then unpack the archive inside
the source folder of its entry. The source is sent with the contest entry and is not in this repository.

The images were captured from virtual machines booted only to produce these samples. The Java images contain
test implants planted on purpose, for the plugin to find: memory-only web handlers that run `id` when they receive a
fixed test header. Do not reuse them.

The images contain the memory of third-party open-source software (the Linux kernel, OpenJDK, Apache Tomcat,
BusyBox and others), each under its own licence.
