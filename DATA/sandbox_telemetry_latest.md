# sandbox_telemetry_parse — 2027-01-01 19:32:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6627869 lines=9474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4275 |
| `process_role_sample` | 4275 |
| `store_fuse_start` | 912 |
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
| `chromeBrowserPssKb` | {'int': 4275} |
| `chromeGpuPssKb` | {'int': 4275} |
| `chromeOtherPssKb` | {'int': 4275} |
| `chromeProcesses` | {'int': 4275} |
| `chromeProfiles` | {'int': 4275} |
| `chromeRendererMaxPssKb` | {'int': 4275} |
| `chromeRendererPssKb` | {'int': 4275} |
| `chromeRenderers` | {'int': 4275} |
| `chromeTabs` | {'int': 4275} |
| `chromeTabsProbedProfiles` | {'int': 4275} |
| `chromeUtilityPssKb` | {'int': 4275} |
| `desktopPssKb` | {'int': 4275} |
| `hostPssKb` | {'int': 4275} |
| `initMode` | {'str': 4275} |
| `kind` | {'str': 4275} |
| `memAvailableKb` | {'int': 4275} |
| `memTotalKb` | {'int': 4275} |
| `memoryTuning` | {'bool': 4275} |
| `otherPssKb` | {'int': 4275} |
| `processes` | {'int': 4275} |
| `pssFallbackProcesses` | {'int': 4275} |
| `pssShmemKb` | {'int': 4275} |
| `shmemKb` | {'int': 4275} |
| `systemdProcesses` | {'int': 4275} |
| `systemdPssKb` | {'int': 4275} |
| `tmpfsDevShmKb` | {'int': 4275} |
| `tmpfsOtherKb` | {'int': 4275} |
| `tmpfsRunKb` | {'int': 4275} |
| `tmpfsRunUserKb` | {'int': 4275} |
| `tmpfsTailnetKb` | {'int': 4275} |
| `tmpfsTotalUsedKb` | {'int': 4275} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4275} |
| `boundedLogPssKb` | {'int': 4275} |
| `boxNodeOtherPssKb` | {'int': 4275} |
| `boxSystemPssKb` | {'int': 4275} |
| `cookiePersistPssKb` | {'int': 4275} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4275} |
| `desktopOtherPssKb` | {'int': 4275} |
| `egressTunnelPssKb` | {'int': 4275} |
| `execDaemonPrimaryPssKb` | {'int': 4275} |
| `execDaemonWindowProcesses` | {'int': 4275} |
| `execDaemonWindowPssKb` | {'int': 4275} |
| `exitWatchPssKb` | {'int': 4275} |
| `kind` | {'str': 4275} |
| `memoryTuning` | {'bool': 4275} |
| `memoryWatchPssKb` | {'int': 4275} |
| `picomPssKb` | {'int': 4275} |
| `playwrightServerPssKb` | {'int': 4275} |
| `playwrightWorkerPssKb` | {'int': 4275} |
| `sandHostPssKb` | {'int': 4275} |
| `sessionSyncPssKb` | {'int': 4275} |
| `storeFusePssKb` | {'int': 4275} |
| `supervisorPssKb` | {'int': 4275} |
| `systemdJournaldPssKb` | {'int': 4275} |
| `systemdOtherPssKb` | {'int': 4275} |
| `trustAnchorsPssKb` | {'int': 4275} |
| `uaGovernorPssKb` | {'int': 4275} |
| `unrecognizedNodeProcesses` | {'int': 4275} |
| `unrecognizedNodePssKb` | {'int': 4275} |
| `unrecognizedOtherPssKb` | {'int': 4275} |
| `webBotAuthPssKb` | {'int': 4275} |
| `websockifyPssKb` | {'int': 4275} |
| `windowRouterPssKb` | {'int': 4275} |
| `x11vncPssKb` | {'int': 4275} |
| `xfcePanelPssKb` | {'int': 4275} |
| `xfwm4PssKb` | {'int': 4275} |
| `xvfbPssKb` | {'int': 4275} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 912} |
| `kind` | {'str': 912} |
| `source` | {'str': 912} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4275 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
