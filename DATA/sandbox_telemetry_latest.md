# sandbox_telemetry_parse — 2027-01-01 22:21:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6810714 lines=9734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4393 |
| `process_role_sample` | 4393 |
| `store_fuse_start` | 936 |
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
| `chromeBrowserPssKb` | {'int': 4393} |
| `chromeGpuPssKb` | {'int': 4393} |
| `chromeOtherPssKb` | {'int': 4393} |
| `chromeProcesses` | {'int': 4393} |
| `chromeProfiles` | {'int': 4393} |
| `chromeRendererMaxPssKb` | {'int': 4393} |
| `chromeRendererPssKb` | {'int': 4393} |
| `chromeRenderers` | {'int': 4393} |
| `chromeTabs` | {'int': 4393} |
| `chromeTabsProbedProfiles` | {'int': 4393} |
| `chromeUtilityPssKb` | {'int': 4393} |
| `desktopPssKb` | {'int': 4393} |
| `hostPssKb` | {'int': 4393} |
| `initMode` | {'str': 4393} |
| `kind` | {'str': 4393} |
| `memAvailableKb` | {'int': 4393} |
| `memTotalKb` | {'int': 4393} |
| `memoryTuning` | {'bool': 4393} |
| `otherPssKb` | {'int': 4393} |
| `processes` | {'int': 4393} |
| `pssFallbackProcesses` | {'int': 4393} |
| `pssShmemKb` | {'int': 4393} |
| `shmemKb` | {'int': 4393} |
| `systemdProcesses` | {'int': 4393} |
| `systemdPssKb` | {'int': 4393} |
| `tmpfsDevShmKb` | {'int': 4393} |
| `tmpfsOtherKb` | {'int': 4393} |
| `tmpfsRunKb` | {'int': 4393} |
| `tmpfsRunUserKb` | {'int': 4393} |
| `tmpfsTailnetKb` | {'int': 4393} |
| `tmpfsTotalUsedKb` | {'int': 4393} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4393} |
| `boundedLogPssKb` | {'int': 4393} |
| `boxNodeOtherPssKb` | {'int': 4393} |
| `boxSystemPssKb` | {'int': 4393} |
| `cookiePersistPssKb` | {'int': 4393} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4393} |
| `desktopOtherPssKb` | {'int': 4393} |
| `egressTunnelPssKb` | {'int': 4393} |
| `execDaemonPrimaryPssKb` | {'int': 4393} |
| `execDaemonWindowProcesses` | {'int': 4393} |
| `execDaemonWindowPssKb` | {'int': 4393} |
| `exitWatchPssKb` | {'int': 4393} |
| `kind` | {'str': 4393} |
| `memoryTuning` | {'bool': 4393} |
| `memoryWatchPssKb` | {'int': 4393} |
| `picomPssKb` | {'int': 4393} |
| `playwrightServerPssKb` | {'int': 4393} |
| `playwrightWorkerPssKb` | {'int': 4393} |
| `sandHostPssKb` | {'int': 4393} |
| `sessionSyncPssKb` | {'int': 4393} |
| `storeFusePssKb` | {'int': 4393} |
| `supervisorPssKb` | {'int': 4393} |
| `systemdJournaldPssKb` | {'int': 4393} |
| `systemdOtherPssKb` | {'int': 4393} |
| `trustAnchorsPssKb` | {'int': 4393} |
| `uaGovernorPssKb` | {'int': 4393} |
| `unrecognizedNodeProcesses` | {'int': 4393} |
| `unrecognizedNodePssKb` | {'int': 4393} |
| `unrecognizedOtherPssKb` | {'int': 4393} |
| `webBotAuthPssKb` | {'int': 4393} |
| `websockifyPssKb` | {'int': 4393} |
| `windowRouterPssKb` | {'int': 4393} |
| `x11vncPssKb` | {'int': 4393} |
| `xfcePanelPssKb` | {'int': 4393} |
| `xfwm4PssKb` | {'int': 4393} |
| `xvfbPssKb` | {'int': 4393} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4393 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
