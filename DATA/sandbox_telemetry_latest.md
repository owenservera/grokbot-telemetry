# sandbox_telemetry_parse — 2027-01-01 10:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6069080 lines=8667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3915 |
| `process_role_sample` | 3915 |
| `store_fuse_start` | 825 |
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
| `chromeBrowserPssKb` | {'int': 3915} |
| `chromeGpuPssKb` | {'int': 3915} |
| `chromeOtherPssKb` | {'int': 3915} |
| `chromeProcesses` | {'int': 3915} |
| `chromeProfiles` | {'int': 3915} |
| `chromeRendererMaxPssKb` | {'int': 3915} |
| `chromeRendererPssKb` | {'int': 3915} |
| `chromeRenderers` | {'int': 3915} |
| `chromeTabs` | {'int': 3915} |
| `chromeTabsProbedProfiles` | {'int': 3915} |
| `chromeUtilityPssKb` | {'int': 3915} |
| `desktopPssKb` | {'int': 3915} |
| `hostPssKb` | {'int': 3915} |
| `initMode` | {'str': 3915} |
| `kind` | {'str': 3915} |
| `memAvailableKb` | {'int': 3915} |
| `memTotalKb` | {'int': 3915} |
| `memoryTuning` | {'bool': 3915} |
| `otherPssKb` | {'int': 3915} |
| `processes` | {'int': 3915} |
| `pssFallbackProcesses` | {'int': 3915} |
| `pssShmemKb` | {'int': 3915} |
| `shmemKb` | {'int': 3915} |
| `systemdProcesses` | {'int': 3915} |
| `systemdPssKb` | {'int': 3915} |
| `tmpfsDevShmKb` | {'int': 3915} |
| `tmpfsOtherKb` | {'int': 3915} |
| `tmpfsRunKb` | {'int': 3915} |
| `tmpfsRunUserKb` | {'int': 3915} |
| `tmpfsTailnetKb` | {'int': 3915} |
| `tmpfsTotalUsedKb` | {'int': 3915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3915} |
| `boundedLogPssKb` | {'int': 3915} |
| `boxNodeOtherPssKb` | {'int': 3915} |
| `boxSystemPssKb` | {'int': 3915} |
| `cookiePersistPssKb` | {'int': 3915} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3915} |
| `desktopOtherPssKb` | {'int': 3915} |
| `egressTunnelPssKb` | {'int': 3915} |
| `execDaemonPrimaryPssKb` | {'int': 3915} |
| `execDaemonWindowProcesses` | {'int': 3915} |
| `execDaemonWindowPssKb` | {'int': 3915} |
| `exitWatchPssKb` | {'int': 3915} |
| `kind` | {'str': 3915} |
| `memoryTuning` | {'bool': 3915} |
| `memoryWatchPssKb` | {'int': 3915} |
| `picomPssKb` | {'int': 3915} |
| `playwrightServerPssKb` | {'int': 3915} |
| `playwrightWorkerPssKb` | {'int': 3915} |
| `sandHostPssKb` | {'int': 3915} |
| `sessionSyncPssKb` | {'int': 3915} |
| `storeFusePssKb` | {'int': 3915} |
| `supervisorPssKb` | {'int': 3915} |
| `systemdJournaldPssKb` | {'int': 3915} |
| `systemdOtherPssKb` | {'int': 3915} |
| `trustAnchorsPssKb` | {'int': 3915} |
| `uaGovernorPssKb` | {'int': 3915} |
| `unrecognizedNodeProcesses` | {'int': 3915} |
| `unrecognizedNodePssKb` | {'int': 3915} |
| `unrecognizedOtherPssKb` | {'int': 3915} |
| `webBotAuthPssKb` | {'int': 3915} |
| `websockifyPssKb` | {'int': 3915} |
| `windowRouterPssKb` | {'int': 3915} |
| `x11vncPssKb` | {'int': 3915} |
| `xfcePanelPssKb` | {'int': 3915} |
| `xfwm4PssKb` | {'int': 3915} |
| `xvfbPssKb` | {'int': 3915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 825} |
| `kind` | {'str': 825} |
| `source` | {'str': 825} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
