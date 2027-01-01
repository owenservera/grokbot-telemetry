# sandbox_telemetry_parse — 2027-01-01 11:41:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6136024 lines=8766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3958 |
| `process_role_sample` | 3958 |
| `store_fuse_start` | 838 |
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
| `chromeBrowserPssKb` | {'int': 3958} |
| `chromeGpuPssKb` | {'int': 3958} |
| `chromeOtherPssKb` | {'int': 3958} |
| `chromeProcesses` | {'int': 3958} |
| `chromeProfiles` | {'int': 3958} |
| `chromeRendererMaxPssKb` | {'int': 3958} |
| `chromeRendererPssKb` | {'int': 3958} |
| `chromeRenderers` | {'int': 3958} |
| `chromeTabs` | {'int': 3958} |
| `chromeTabsProbedProfiles` | {'int': 3958} |
| `chromeUtilityPssKb` | {'int': 3958} |
| `desktopPssKb` | {'int': 3958} |
| `hostPssKb` | {'int': 3958} |
| `initMode` | {'str': 3958} |
| `kind` | {'str': 3958} |
| `memAvailableKb` | {'int': 3958} |
| `memTotalKb` | {'int': 3958} |
| `memoryTuning` | {'bool': 3958} |
| `otherPssKb` | {'int': 3958} |
| `processes` | {'int': 3958} |
| `pssFallbackProcesses` | {'int': 3958} |
| `pssShmemKb` | {'int': 3958} |
| `shmemKb` | {'int': 3958} |
| `systemdProcesses` | {'int': 3958} |
| `systemdPssKb` | {'int': 3958} |
| `tmpfsDevShmKb` | {'int': 3958} |
| `tmpfsOtherKb` | {'int': 3958} |
| `tmpfsRunKb` | {'int': 3958} |
| `tmpfsRunUserKb` | {'int': 3958} |
| `tmpfsTailnetKb` | {'int': 3958} |
| `tmpfsTotalUsedKb` | {'int': 3958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3958} |
| `boundedLogPssKb` | {'int': 3958} |
| `boxNodeOtherPssKb` | {'int': 3958} |
| `boxSystemPssKb` | {'int': 3958} |
| `cookiePersistPssKb` | {'int': 3958} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3958} |
| `desktopOtherPssKb` | {'int': 3958} |
| `egressTunnelPssKb` | {'int': 3958} |
| `execDaemonPrimaryPssKb` | {'int': 3958} |
| `execDaemonWindowProcesses` | {'int': 3958} |
| `execDaemonWindowPssKb` | {'int': 3958} |
| `exitWatchPssKb` | {'int': 3958} |
| `kind` | {'str': 3958} |
| `memoryTuning` | {'bool': 3958} |
| `memoryWatchPssKb` | {'int': 3958} |
| `picomPssKb` | {'int': 3958} |
| `playwrightServerPssKb` | {'int': 3958} |
| `playwrightWorkerPssKb` | {'int': 3958} |
| `sandHostPssKb` | {'int': 3958} |
| `sessionSyncPssKb` | {'int': 3958} |
| `storeFusePssKb` | {'int': 3958} |
| `supervisorPssKb` | {'int': 3958} |
| `systemdJournaldPssKb` | {'int': 3958} |
| `systemdOtherPssKb` | {'int': 3958} |
| `trustAnchorsPssKb` | {'int': 3958} |
| `uaGovernorPssKb` | {'int': 3958} |
| `unrecognizedNodeProcesses` | {'int': 3958} |
| `unrecognizedNodePssKb` | {'int': 3958} |
| `unrecognizedOtherPssKb` | {'int': 3958} |
| `webBotAuthPssKb` | {'int': 3958} |
| `websockifyPssKb` | {'int': 3958} |
| `windowRouterPssKb` | {'int': 3958} |
| `x11vncPssKb` | {'int': 3958} |
| `xfcePanelPssKb` | {'int': 3958} |
| `xfwm4PssKb` | {'int': 3958} |
| `xvfbPssKb` | {'int': 3958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 838} |
| `kind` | {'str': 838} |
| `source` | {'str': 838} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
