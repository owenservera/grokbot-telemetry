# sandbox_telemetry_parse — 2027-01-01 01:20:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5465392 lines=7797
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3526 |
| `process_role_sample` | 3526 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3526} |
| `chromeGpuPssKb` | {'int': 3526} |
| `chromeOtherPssKb` | {'int': 3526} |
| `chromeProcesses` | {'int': 3526} |
| `chromeProfiles` | {'int': 3526} |
| `chromeRendererMaxPssKb` | {'int': 3526} |
| `chromeRendererPssKb` | {'int': 3526} |
| `chromeRenderers` | {'int': 3526} |
| `chromeTabs` | {'int': 3526} |
| `chromeTabsProbedProfiles` | {'int': 3526} |
| `chromeUtilityPssKb` | {'int': 3526} |
| `desktopPssKb` | {'int': 3526} |
| `hostPssKb` | {'int': 3526} |
| `initMode` | {'str': 3526} |
| `kind` | {'str': 3526} |
| `memAvailableKb` | {'int': 3526} |
| `memTotalKb` | {'int': 3526} |
| `memoryTuning` | {'bool': 3526} |
| `otherPssKb` | {'int': 3526} |
| `processes` | {'int': 3526} |
| `pssFallbackProcesses` | {'int': 3526} |
| `pssShmemKb` | {'int': 3526} |
| `shmemKb` | {'int': 3526} |
| `systemdProcesses` | {'int': 3526} |
| `systemdPssKb` | {'int': 3526} |
| `tmpfsDevShmKb` | {'int': 3526} |
| `tmpfsOtherKb` | {'int': 3526} |
| `tmpfsRunKb` | {'int': 3526} |
| `tmpfsRunUserKb` | {'int': 3526} |
| `tmpfsTailnetKb` | {'int': 3526} |
| `tmpfsTotalUsedKb` | {'int': 3526} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3526} |
| `boundedLogPssKb` | {'int': 3526} |
| `boxNodeOtherPssKb` | {'int': 3526} |
| `boxSystemPssKb` | {'int': 3526} |
| `cookiePersistPssKb` | {'int': 3526} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3526} |
| `desktopOtherPssKb` | {'int': 3526} |
| `egressTunnelPssKb` | {'int': 3526} |
| `execDaemonPrimaryPssKb` | {'int': 3526} |
| `execDaemonWindowProcesses` | {'int': 3526} |
| `execDaemonWindowPssKb` | {'int': 3526} |
| `exitWatchPssKb` | {'int': 3526} |
| `kind` | {'str': 3526} |
| `memoryTuning` | {'bool': 3526} |
| `memoryWatchPssKb` | {'int': 3526} |
| `picomPssKb` | {'int': 3526} |
| `playwrightServerPssKb` | {'int': 3526} |
| `playwrightWorkerPssKb` | {'int': 3526} |
| `sandHostPssKb` | {'int': 3526} |
| `sessionSyncPssKb` | {'int': 3526} |
| `storeFusePssKb` | {'int': 3526} |
| `supervisorPssKb` | {'int': 3526} |
| `systemdJournaldPssKb` | {'int': 3526} |
| `systemdOtherPssKb` | {'int': 3526} |
| `trustAnchorsPssKb` | {'int': 3526} |
| `uaGovernorPssKb` | {'int': 3526} |
| `unrecognizedNodeProcesses` | {'int': 3526} |
| `unrecognizedNodePssKb` | {'int': 3526} |
| `unrecognizedOtherPssKb` | {'int': 3526} |
| `webBotAuthPssKb` | {'int': 3526} |
| `websockifyPssKb` | {'int': 3526} |
| `windowRouterPssKb` | {'int': 3526} |
| `x11vncPssKb` | {'int': 3526} |
| `xfcePanelPssKb` | {'int': 3526} |
| `xfwm4PssKb` | {'int': 3526} |
| `xvfbPssKb` | {'int': 3526} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3526 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
