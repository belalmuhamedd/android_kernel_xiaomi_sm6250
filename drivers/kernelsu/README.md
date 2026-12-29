# KernelSU-Next kernel source

This directory vendors the kernel subtree from
`belalmuhamedd/KernelSU-Next` branch `legacy`, commit
`9eca83a4600045c367303185f5176e7292f17a6a` (KernelSU-Next 3.4.2).

The source is pinned in this kernel tree rather than downloaded during builds.
Update it deliberately, preserving the manual-hook integration in the kernel.

SUSFS integration uses the current upstream patch interface. The old
`KSU_SUSFS_SUS_SU` option is not defined by that interface and is not enabled;
the target kernel uses KernelSU's manual syscall hooks.
