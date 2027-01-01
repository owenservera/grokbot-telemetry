# sandbox_telemetry_parse — 2027-01-01 20:25:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6685305 lines=9557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4312 |
| `process_role_sample` | 4312 |
| `store_fuse_start` | 921 |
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
| `chromeBrowserPssKb` | {'int': 4312} |
| `chromeGpuPssKb` | {'int': 4312} |
| `chromeOtherPssKb` | {'int': 4312} |
| `chromeProcesses` | {'int': 4312} |
| `chromeProfiles` | {'int': 4312} |
| `chromeRendererMaxPssKb` | {'int': 4312} |
| `chromeRendererPssKb` | {'int': 4312} |
| `chromeRenderers` | {'int': 4312} |
| `chromeTabs` | {'int': 4312} |
| `chromeTabsProbedProfiles` | {'int': 4312} |
| `chromeUtilityPssKb` | {'int': 4312} |
| `desktopPssKb` | {'int': 4312} |
| `hostPssKb` | {'int': 4312} |
| `initMode` | {'str': 4312} |
| `kind` | {'str': 4312} |
| `memAvailableKb` | {'int': 4312} |
| `memTotalKb` | {'int': 4312} |
| `memoryTuning` | {'bool': 4312} |
| `otherPssKb` | {'int': 4312} |
| `processes` | {'int': 4312} |
| `pssFallbackProcesses` | {'int': 4312} |
| `pssShmemKb` | {'int': 4312} |
| `shmemKb` | {'int': 4312} |
| `systemdProcesses` | {'int': 4312} |
| `systemdPssKb` | {'int': 4312} |
| `tmpfsDevShmKb` | {'int': 4312} |
| `tmpfsOtherKb` | {'int': 4312} |
| `tmpfsRunKb` | {'int': 4312} |
| `tmpfsRunUserKb` | {'int': 4312} |
| `tmpfsTailnetKb` | {'int': 4312} |
| `tmpfsTotalUsedKb` | {'int': 4312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4312} |
| `boundedLogPssKb` | {'int': 4312} |
| `boxNodeOtherPssKb` | {'int': 4312} |
| `boxSystemPssKb` | {'int': 4312} |
| `cookiePersistPssKb` | {'int': 4312} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4312} |
| `desktopOtherPssKb` | {'int': 4312} |
| `egressTunnelPssKb` | {'int': 4312} |
| `execDaemonPrimaryPssKb` | {'int': 4312} |
| `execDaemonWindowProcesses` | {'int': 4312} |
| `execDaemonWindowPssKb` | {'int': 4312} |
| `exitWatchPssKb` | {'int': 4312} |
| `kind` | {'str': 4312} |
| `memoryTuning` | {'bool': 4312} |
| `memoryWatchPssKb` | {'int': 4312} |
| `picomPssKb` | {'int': 4312} |
| `playwrightServerPssKb` | {'int': 4312} |
| `playwrightWorkerPssKb` | {'int': 4312} |
| `sandHostPssKb` | {'int': 4312} |
| `sessionSyncPssKb` | {'int': 4312} |
| `storeFusePssKb` | {'int': 4312} |
| `supervisorPssKb` | {'int': 4312} |
| `systemdJournaldPssKb` | {'int': 4312} |
| `systemdOtherPssKb` | {'int': 4312} |
| `trustAnchorsPssKb` | {'int': 4312} |
| `uaGovernorPssKb` | {'int': 4312} |
| `unrecognizedNodeProcesses` | {'int': 4312} |
| `unrecognizedNodePssKb` | {'int': 4312} |
| `unrecognizedOtherPssKb` | {'int': 4312} |
| `webBotAuthPssKb` | {'int': 4312} |
| `websockifyPssKb` | {'int': 4312} |
| `windowRouterPssKb` | {'int': 4312} |
| `x11vncPssKb` | {'int': 4312} |
| `xfcePanelPssKb` | {'int': 4312} |
| `xfwm4PssKb` | {'int': 4312} |
| `xvfbPssKb` | {'int': 4312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 921} |
| `kind` | {'str': 921} |
| `source` | {'str': 921} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
