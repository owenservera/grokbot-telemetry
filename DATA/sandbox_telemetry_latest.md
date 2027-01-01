# sandbox_telemetry_parse — 2027-01-01 15:38:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6376472 lines=9112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4113 |
| `process_role_sample` | 4113 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4113} |
| `chromeGpuPssKb` | {'int': 4113} |
| `chromeOtherPssKb` | {'int': 4113} |
| `chromeProcesses` | {'int': 4113} |
| `chromeProfiles` | {'int': 4113} |
| `chromeRendererMaxPssKb` | {'int': 4113} |
| `chromeRendererPssKb` | {'int': 4113} |
| `chromeRenderers` | {'int': 4113} |
| `chromeTabs` | {'int': 4113} |
| `chromeTabsProbedProfiles` | {'int': 4113} |
| `chromeUtilityPssKb` | {'int': 4113} |
| `desktopPssKb` | {'int': 4113} |
| `hostPssKb` | {'int': 4113} |
| `initMode` | {'str': 4113} |
| `kind` | {'str': 4113} |
| `memAvailableKb` | {'int': 4113} |
| `memTotalKb` | {'int': 4113} |
| `memoryTuning` | {'bool': 4113} |
| `otherPssKb` | {'int': 4113} |
| `processes` | {'int': 4113} |
| `pssFallbackProcesses` | {'int': 4113} |
| `pssShmemKb` | {'int': 4113} |
| `shmemKb` | {'int': 4113} |
| `systemdProcesses` | {'int': 4113} |
| `systemdPssKb` | {'int': 4113} |
| `tmpfsDevShmKb` | {'int': 4113} |
| `tmpfsOtherKb` | {'int': 4113} |
| `tmpfsRunKb` | {'int': 4113} |
| `tmpfsRunUserKb` | {'int': 4113} |
| `tmpfsTailnetKb` | {'int': 4113} |
| `tmpfsTotalUsedKb` | {'int': 4113} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4113} |
| `boundedLogPssKb` | {'int': 4113} |
| `boxNodeOtherPssKb` | {'int': 4113} |
| `boxSystemPssKb` | {'int': 4113} |
| `cookiePersistPssKb` | {'int': 4113} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4113} |
| `desktopOtherPssKb` | {'int': 4113} |
| `egressTunnelPssKb` | {'int': 4113} |
| `execDaemonPrimaryPssKb` | {'int': 4113} |
| `execDaemonWindowProcesses` | {'int': 4113} |
| `execDaemonWindowPssKb` | {'int': 4113} |
| `exitWatchPssKb` | {'int': 4113} |
| `kind` | {'str': 4113} |
| `memoryTuning` | {'bool': 4113} |
| `memoryWatchPssKb` | {'int': 4113} |
| `picomPssKb` | {'int': 4113} |
| `playwrightServerPssKb` | {'int': 4113} |
| `playwrightWorkerPssKb` | {'int': 4113} |
| `sandHostPssKb` | {'int': 4113} |
| `sessionSyncPssKb` | {'int': 4113} |
| `storeFusePssKb` | {'int': 4113} |
| `supervisorPssKb` | {'int': 4113} |
| `systemdJournaldPssKb` | {'int': 4113} |
| `systemdOtherPssKb` | {'int': 4113} |
| `trustAnchorsPssKb` | {'int': 4113} |
| `uaGovernorPssKb` | {'int': 4113} |
| `unrecognizedNodeProcesses` | {'int': 4113} |
| `unrecognizedNodePssKb` | {'int': 4113} |
| `unrecognizedOtherPssKb` | {'int': 4113} |
| `webBotAuthPssKb` | {'int': 4113} |
| `websockifyPssKb` | {'int': 4113} |
| `windowRouterPssKb` | {'int': 4113} |
| `x11vncPssKb` | {'int': 4113} |
| `xfcePanelPssKb` | {'int': 4113} |
| `xfwm4PssKb` | {'int': 4113} |
| `xvfbPssKb` | {'int': 4113} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4113 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
