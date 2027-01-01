# sandbox_telemetry_parse — 2027-01-01 11:54:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6145372 lines=8780
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3964 |
| `process_role_sample` | 3964 |
| `store_fuse_start` | 840 |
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
| `chromeBrowserPssKb` | {'int': 3964} |
| `chromeGpuPssKb` | {'int': 3964} |
| `chromeOtherPssKb` | {'int': 3964} |
| `chromeProcesses` | {'int': 3964} |
| `chromeProfiles` | {'int': 3964} |
| `chromeRendererMaxPssKb` | {'int': 3964} |
| `chromeRendererPssKb` | {'int': 3964} |
| `chromeRenderers` | {'int': 3964} |
| `chromeTabs` | {'int': 3964} |
| `chromeTabsProbedProfiles` | {'int': 3964} |
| `chromeUtilityPssKb` | {'int': 3964} |
| `desktopPssKb` | {'int': 3964} |
| `hostPssKb` | {'int': 3964} |
| `initMode` | {'str': 3964} |
| `kind` | {'str': 3964} |
| `memAvailableKb` | {'int': 3964} |
| `memTotalKb` | {'int': 3964} |
| `memoryTuning` | {'bool': 3964} |
| `otherPssKb` | {'int': 3964} |
| `processes` | {'int': 3964} |
| `pssFallbackProcesses` | {'int': 3964} |
| `pssShmemKb` | {'int': 3964} |
| `shmemKb` | {'int': 3964} |
| `systemdProcesses` | {'int': 3964} |
| `systemdPssKb` | {'int': 3964} |
| `tmpfsDevShmKb` | {'int': 3964} |
| `tmpfsOtherKb` | {'int': 3964} |
| `tmpfsRunKb` | {'int': 3964} |
| `tmpfsRunUserKb` | {'int': 3964} |
| `tmpfsTailnetKb` | {'int': 3964} |
| `tmpfsTotalUsedKb` | {'int': 3964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3964} |
| `boundedLogPssKb` | {'int': 3964} |
| `boxNodeOtherPssKb` | {'int': 3964} |
| `boxSystemPssKb` | {'int': 3964} |
| `cookiePersistPssKb` | {'int': 3964} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3964} |
| `desktopOtherPssKb` | {'int': 3964} |
| `egressTunnelPssKb` | {'int': 3964} |
| `execDaemonPrimaryPssKb` | {'int': 3964} |
| `execDaemonWindowProcesses` | {'int': 3964} |
| `execDaemonWindowPssKb` | {'int': 3964} |
| `exitWatchPssKb` | {'int': 3964} |
| `kind` | {'str': 3964} |
| `memoryTuning` | {'bool': 3964} |
| `memoryWatchPssKb` | {'int': 3964} |
| `picomPssKb` | {'int': 3964} |
| `playwrightServerPssKb` | {'int': 3964} |
| `playwrightWorkerPssKb` | {'int': 3964} |
| `sandHostPssKb` | {'int': 3964} |
| `sessionSyncPssKb` | {'int': 3964} |
| `storeFusePssKb` | {'int': 3964} |
| `supervisorPssKb` | {'int': 3964} |
| `systemdJournaldPssKb` | {'int': 3964} |
| `systemdOtherPssKb` | {'int': 3964} |
| `trustAnchorsPssKb` | {'int': 3964} |
| `uaGovernorPssKb` | {'int': 3964} |
| `unrecognizedNodeProcesses` | {'int': 3964} |
| `unrecognizedNodePssKb` | {'int': 3964} |
| `unrecognizedOtherPssKb` | {'int': 3964} |
| `webBotAuthPssKb` | {'int': 3964} |
| `websockifyPssKb` | {'int': 3964} |
| `windowRouterPssKb` | {'int': 3964} |
| `x11vncPssKb` | {'int': 3964} |
| `xfcePanelPssKb` | {'int': 3964} |
| `xfwm4PssKb` | {'int': 3964} |
| `xvfbPssKb` | {'int': 3964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 840} |
| `kind` | {'str': 840} |
| `source` | {'str': 840} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
