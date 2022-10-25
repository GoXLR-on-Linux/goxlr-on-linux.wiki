The GoXLR is beginning to see 'out of box' support under various distributions, while the need to initialise under Windows is still present for basic use cases (we've solved this in the GoXLR Utility, but that's still a heavy work in progress), channel splitting and audio output are now handled by the kernel and ALSA Use Case Manager (UCM), deprecating the need to utilise the script.

This page will detail the requirements needed for out of box support.

### Kernels
The follow kernel versions will allow audio output on the GoXLR (check with `uname -r`):

```
5.15 Kernels: 5.15.44+ (LTS Kernel)
5.16 Kernels: Not available, 5.16 is End of Life, please upgrade.
5.17 Kernels: 5.17.13+
5.18 Kernels: 5.18.2+
5.19 Kernels: Fully supported except for versions 5.19.9 to 5.19.12
6.0: Fully Supported
```

### Alsa UCM
The `alsa-ucm-conf` package on arch / debian based distributions, the `alsa-ucm` package on fedora:

```
1.2.6+  - Support for all channels except Sample Capture
1.2.7   - Support for all channels
1.2.7.1 - Currently broken, bug has been fixed but not released.
1.2.7.2+ - Fully supported
```

If you're currently running 1.2.7.1, you can apply the following fix manually to restore GoXLR functionality [2cc5a68](https://github.com/alsa-project/alsa-ucm-conf/commit/2cc5a68e9798bc3226e2349fad5d3faa886368c1)

### Pipewire
Pipewire support for the GoXLR with the above appears to be good, audio output works correctly and there's no noticeable latency, this is currently our recommended method of utilising the GoXLR. Pipewire availability is relatively common now, being the default in Pop_OS!, Arch and Fedora. Ubuntu plans to move to pipewire for their 22.10 release.

### Pulse Audio
With the above, audio output does work with pulse, however there appears to be around 300ms of audio latency. Not much research has been do into this as most the developers here use Pipewire, so it may be solvable. If you're forced to use pulse for any reason and cannot switch, it's currently recommended that you utilise the script, as the Jack implementation doesn't have the latency observed here.