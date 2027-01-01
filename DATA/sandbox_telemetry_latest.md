# sandbox_telemetry_parse — 2027-01-01 04:37:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5678003 lines=8103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3663 |
| `process_role_sample` | 3663 |
| `store_fuse_start` | 765 |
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
| `chromeBrowserPssKb` | {'int': 3663} |
| `chromeGpuPssKb` | {'int': 3663} |
| `chromeOtherPssKb` | {'int': 3663} |
| `chromeProcesses` | {'int': 3663} |
| `chromeProfiles` | {'int': 3663} |
| `chromeRendererMaxPssKb` | {'int': 3663} |
| `chromeRendererPssKb` | {'int': 3663} |
| `chromeRenderers` | {'int': 3663} |
| `chromeTabs` | {'int': 3663} |
| `chromeTabsProbedProfiles` | {'int': 3663} |
| `chromeUtilityPssKb` | {'int': 3663} |
| `desktopPssKb` | {'int': 3663} |
| `hostPssKb` | {'int': 3663} |
| `initMode` | {'str': 3663} |
| `kind` | {'str': 3663} |
| `memAvailableKb` | {'int': 3663} |
| `memTotalKb` | {'int': 3663} |
| `memoryTuning` | {'bool': 3663} |
| `otherPssKb` | {'int': 3663} |
| `processes` | {'int': 3663} |
| `pssFallbackProcesses` | {'int': 3663} |
| `pssShmemKb` | {'int': 3663} |
| `shmemKb` | {'int': 3663} |
| `systemdProcesses` | {'int': 3663} |
| `systemdPssKb` | {'int': 3663} |
| `tmpfsDevShmKb` | {'int': 3663} |
| `tmpfsOtherKb` | {'int': 3663} |
| `tmpfsRunKb` | {'int': 3663} |
| `tmpfsRunUserKb` | {'int': 3663} |
| `tmpfsTailnetKb` | {'int': 3663} |
| `tmpfsTotalUsedKb` | {'int': 3663} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3663} |
| `boundedLogPssKb` | {'int': 3663} |
| `boxNodeOtherPssKb` | {'int': 3663} |
| `boxSystemPssKb` | {'int': 3663} |
| `cookiePersistPssKb` | {'int': 3663} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3663} |
| `desktopOtherPssKb` | {'int': 3663} |
| `egressTunnelPssKb` | {'int': 3663} |
| `execDaemonPrimaryPssKb` | {'int': 3663} |
| `execDaemonWindowProcesses` | {'int': 3663} |
| `execDaemonWindowPssKb` | {'int': 3663} |
| `exitWatchPssKb` | {'int': 3663} |
| `kind` | {'str': 3663} |
| `memoryTuning` | {'bool': 3663} |
| `memoryWatchPssKb` | {'int': 3663} |
| `picomPssKb` | {'int': 3663} |
| `playwrightServerPssKb` | {'int': 3663} |
| `playwrightWorkerPssKb` | {'int': 3663} |
| `sandHostPssKb` | {'int': 3663} |
| `sessionSyncPssKb` | {'int': 3663} |
| `storeFusePssKb` | {'int': 3663} |
| `supervisorPssKb` | {'int': 3663} |
| `systemdJournaldPssKb` | {'int': 3663} |
| `systemdOtherPssKb` | {'int': 3663} |
| `trustAnchorsPssKb` | {'int': 3663} |
| `uaGovernorPssKb` | {'int': 3663} |
| `unrecognizedNodeProcesses` | {'int': 3663} |
| `unrecognizedNodePssKb` | {'int': 3663} |
| `unrecognizedOtherPssKb` | {'int': 3663} |
| `webBotAuthPssKb` | {'int': 3663} |
| `websockifyPssKb` | {'int': 3663} |
| `windowRouterPssKb` | {'int': 3663} |
| `x11vncPssKb` | {'int': 3663} |
| `xfcePanelPssKb` | {'int': 3663} |
| `xfwm4PssKb` | {'int': 3663} |
| `xvfbPssKb` | {'int': 3663} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3663 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
