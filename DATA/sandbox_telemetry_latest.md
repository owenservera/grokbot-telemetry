# sandbox_telemetry_parse — 2027-01-02 10:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7619636 lines=10885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4915 |
| `process_role_sample` | 4915 |
| `store_fuse_start` | 1043 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4915} |
| `chromeGpuPssKb` | {'int': 4915} |
| `chromeOtherPssKb` | {'int': 4915} |
| `chromeProcesses` | {'int': 4915} |
| `chromeProfiles` | {'int': 4915} |
| `chromeRendererMaxPssKb` | {'int': 4915} |
| `chromeRendererPssKb` | {'int': 4915} |
| `chromeRenderers` | {'int': 4915} |
| `chromeTabs` | {'int': 4915} |
| `chromeTabsProbedProfiles` | {'int': 4915} |
| `chromeUtilityPssKb` | {'int': 4915} |
| `desktopPssKb` | {'int': 4915} |
| `hostPssKb` | {'int': 4915} |
| `initMode` | {'str': 4915} |
| `kind` | {'str': 4915} |
| `memAvailableKb` | {'int': 4915} |
| `memTotalKb` | {'int': 4915} |
| `memoryTuning` | {'bool': 4915} |
| `otherPssKb` | {'int': 4915} |
| `processes` | {'int': 4915} |
| `pssFallbackProcesses` | {'int': 4915} |
| `pssShmemKb` | {'int': 4915} |
| `shmemKb` | {'int': 4915} |
| `systemdProcesses` | {'int': 4915} |
| `systemdPssKb` | {'int': 4915} |
| `tmpfsDevShmKb` | {'int': 4915} |
| `tmpfsOtherKb` | {'int': 4915} |
| `tmpfsRunKb` | {'int': 4915} |
| `tmpfsRunUserKb` | {'int': 4915} |
| `tmpfsTailnetKb` | {'int': 4915} |
| `tmpfsTotalUsedKb` | {'int': 4915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4915} |
| `boundedLogPssKb` | {'int': 4915} |
| `boxNodeOtherPssKb` | {'int': 4915} |
| `boxSystemPssKb` | {'int': 4915} |
| `cookiePersistPssKb` | {'int': 4915} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4915} |
| `desktopOtherPssKb` | {'int': 4915} |
| `egressTunnelPssKb` | {'int': 4915} |
| `execDaemonPrimaryPssKb` | {'int': 4915} |
| `execDaemonWindowProcesses` | {'int': 4915} |
| `execDaemonWindowPssKb` | {'int': 4915} |
| `exitWatchPssKb` | {'int': 4915} |
| `kind` | {'str': 4915} |
| `memoryTuning` | {'bool': 4915} |
| `memoryWatchPssKb` | {'int': 4915} |
| `picomPssKb` | {'int': 4915} |
| `playwrightServerPssKb` | {'int': 4915} |
| `playwrightWorkerPssKb` | {'int': 4915} |
| `sandHostPssKb` | {'int': 4915} |
| `sessionSyncPssKb` | {'int': 4915} |
| `storeFusePssKb` | {'int': 4915} |
| `supervisorPssKb` | {'int': 4915} |
| `systemdJournaldPssKb` | {'int': 4915} |
| `systemdOtherPssKb` | {'int': 4915} |
| `trustAnchorsPssKb` | {'int': 4915} |
| `uaGovernorPssKb` | {'int': 4915} |
| `unrecognizedNodeProcesses` | {'int': 4915} |
| `unrecognizedNodePssKb` | {'int': 4915} |
| `unrecognizedOtherPssKb` | {'int': 4915} |
| `webBotAuthPssKb` | {'int': 4915} |
| `websockifyPssKb` | {'int': 4915} |
| `windowRouterPssKb` | {'int': 4915} |
| `x11vncPssKb` | {'int': 4915} |
| `xfcePanelPssKb` | {'int': 4915} |
| `xfwm4PssKb` | {'int': 4915} |
| `xvfbPssKb` | {'int': 4915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
