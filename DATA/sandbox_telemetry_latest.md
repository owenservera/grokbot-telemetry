# sandbox_telemetry_parse — 2027-01-01 13:54:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6266506 lines=8956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4042 |
| `process_role_sample` | 4042 |
| `store_fuse_start` | 860 |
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
| `chromeBrowserPssKb` | {'int': 4042} |
| `chromeGpuPssKb` | {'int': 4042} |
| `chromeOtherPssKb` | {'int': 4042} |
| `chromeProcesses` | {'int': 4042} |
| `chromeProfiles` | {'int': 4042} |
| `chromeRendererMaxPssKb` | {'int': 4042} |
| `chromeRendererPssKb` | {'int': 4042} |
| `chromeRenderers` | {'int': 4042} |
| `chromeTabs` | {'int': 4042} |
| `chromeTabsProbedProfiles` | {'int': 4042} |
| `chromeUtilityPssKb` | {'int': 4042} |
| `desktopPssKb` | {'int': 4042} |
| `hostPssKb` | {'int': 4042} |
| `initMode` | {'str': 4042} |
| `kind` | {'str': 4042} |
| `memAvailableKb` | {'int': 4042} |
| `memTotalKb` | {'int': 4042} |
| `memoryTuning` | {'bool': 4042} |
| `otherPssKb` | {'int': 4042} |
| `processes` | {'int': 4042} |
| `pssFallbackProcesses` | {'int': 4042} |
| `pssShmemKb` | {'int': 4042} |
| `shmemKb` | {'int': 4042} |
| `systemdProcesses` | {'int': 4042} |
| `systemdPssKb` | {'int': 4042} |
| `tmpfsDevShmKb` | {'int': 4042} |
| `tmpfsOtherKb` | {'int': 4042} |
| `tmpfsRunKb` | {'int': 4042} |
| `tmpfsRunUserKb` | {'int': 4042} |
| `tmpfsTailnetKb` | {'int': 4042} |
| `tmpfsTotalUsedKb` | {'int': 4042} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4042} |
| `boundedLogPssKb` | {'int': 4042} |
| `boxNodeOtherPssKb` | {'int': 4042} |
| `boxSystemPssKb` | {'int': 4042} |
| `cookiePersistPssKb` | {'int': 4042} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4042} |
| `desktopOtherPssKb` | {'int': 4042} |
| `egressTunnelPssKb` | {'int': 4042} |
| `execDaemonPrimaryPssKb` | {'int': 4042} |
| `execDaemonWindowProcesses` | {'int': 4042} |
| `execDaemonWindowPssKb` | {'int': 4042} |
| `exitWatchPssKb` | {'int': 4042} |
| `kind` | {'str': 4042} |
| `memoryTuning` | {'bool': 4042} |
| `memoryWatchPssKb` | {'int': 4042} |
| `picomPssKb` | {'int': 4042} |
| `playwrightServerPssKb` | {'int': 4042} |
| `playwrightWorkerPssKb` | {'int': 4042} |
| `sandHostPssKb` | {'int': 4042} |
| `sessionSyncPssKb` | {'int': 4042} |
| `storeFusePssKb` | {'int': 4042} |
| `supervisorPssKb` | {'int': 4042} |
| `systemdJournaldPssKb` | {'int': 4042} |
| `systemdOtherPssKb` | {'int': 4042} |
| `trustAnchorsPssKb` | {'int': 4042} |
| `uaGovernorPssKb` | {'int': 4042} |
| `unrecognizedNodeProcesses` | {'int': 4042} |
| `unrecognizedNodePssKb` | {'int': 4042} |
| `unrecognizedOtherPssKb` | {'int': 4042} |
| `webBotAuthPssKb` | {'int': 4042} |
| `websockifyPssKb` | {'int': 4042} |
| `windowRouterPssKb` | {'int': 4042} |
| `x11vncPssKb` | {'int': 4042} |
| `xfcePanelPssKb` | {'int': 4042} |
| `xfwm4PssKb` | {'int': 4042} |
| `xvfbPssKb` | {'int': 4042} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 860} |
| `kind` | {'str': 860} |
| `source` | {'str': 860} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4042 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
