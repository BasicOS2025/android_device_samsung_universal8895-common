# Android 17 BPF boot gate

Source: LineageOS/android_packages_modules_Connectivity lineage-24.0, bpf/loader/netbpfload.rc (blob a937d7e6feaee2a3a968b6bfb43ac8f3710967b8). The load-bpf-programs action runs exec_start bpfloader, waits for bpf.progs_loaded=1, restores kptr_restrict, runs netd1shot and starts netd. The APEX overrides the placeholder service. A failed loader can block boot or request reboot. This is a hypothesis, not a diagnosed device failure.

For an isolated diagnostic build, inspect the actual APEX rc and remove its reboot_on_failure only for log collection. Do not falsely set bpf.progs_loaded=1: netd and framework consumers may require actual pinned maps. A full no-BPF mode needs explicit alternative behavior in those consumers. Keep kernel BPF enabled until that work is verified. No network security bypass or production use; use disposable offline test data. Collect recovery pstore and adb logs. No system source modification or build yet.
