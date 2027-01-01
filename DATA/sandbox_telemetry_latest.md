# sandbox_telemetry_parse — 2027-01-01 04:42:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5684217 lines=8112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3667 |
| `process_role_sample` | 3667 |
| `store_fuse_start` | 766 |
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
| `chromeBrowserPssKb` | {'int': 3667} |
| `chromeGpuPssKb` | {'int': 3667} |
| `chromeOtherPssKb` | {'int': 3667} |
| `chromeProcesses` | {'int': 3667} |
| `chromeProfiles` | {'int': 3667} |
| `chromeRendererMaxPssKb` | {'int': 3667} |
| `chromeRendererPssKb` | {'int': 3667} |
| `chromeRenderers` | {'int': 3667} |
| `chromeTabs` | {'int': 3667} |
| `chromeTabsProbedProfiles` | {'int': 3667} |
| `chromeUtilityPssKb` | {'int': 3667} |
| `desktopPssKb` | {'int': 3667} |
| `hostPssKb` | {'int': 3667} |
| `initMode` | {'str': 3667} |
| `kind` | {'str': 3667} |
| `memAvailableKb` | {'int': 3667} |
| `memTotalKb` | {'int': 3667} |
| `memoryTuning` | {'bool': 3667} |
| `otherPssKb` | {'int': 3667} |
| `processes` | {'int': 3667} |
| `pssFallbackProcesses` | {'int': 3667} |
| `pssShmemKb` | {'int': 3667} |
| `shmemKb` | {'int': 3667} |
| `systemdProcesses` | {'int': 3667} |
| `systemdPssKb` | {'int': 3667} |
| `tmpfsDevShmKb` | {'int': 3667} |
| `tmpfsOtherKb` | {'int': 3667} |
| `tmpfsRunKb` | {'int': 3667} |
| `tmpfsRunUserKb` | {'int': 3667} |
| `tmpfsTailnetKb` | {'int': 3667} |
| `tmpfsTotalUsedKb` | {'int': 3667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3667} |
| `boundedLogPssKb` | {'int': 3667} |
| `boxNodeOtherPssKb` | {'int': 3667} |
| `boxSystemPssKb` | {'int': 3667} |
| `cookiePersistPssKb` | {'int': 3667} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3667} |
| `desktopOtherPssKb` | {'int': 3667} |
| `egressTunnelPssKb` | {'int': 3667} |
| `execDaemonPrimaryPssKb` | {'int': 3667} |
| `execDaemonWindowProcesses` | {'int': 3667} |
| `execDaemonWindowPssKb` | {'int': 3667} |
| `exitWatchPssKb` | {'int': 3667} |
| `kind` | {'str': 3667} |
| `memoryTuning` | {'bool': 3667} |
| `memoryWatchPssKb` | {'int': 3667} |
| `picomPssKb` | {'int': 3667} |
| `playwrightServerPssKb` | {'int': 3667} |
| `playwrightWorkerPssKb` | {'int': 3667} |
| `sandHostPssKb` | {'int': 3667} |
| `sessionSyncPssKb` | {'int': 3667} |
| `storeFusePssKb` | {'int': 3667} |
| `supervisorPssKb` | {'int': 3667} |
| `systemdJournaldPssKb` | {'int': 3667} |
| `systemdOtherPssKb` | {'int': 3667} |
| `trustAnchorsPssKb` | {'int': 3667} |
| `uaGovernorPssKb` | {'int': 3667} |
| `unrecognizedNodeProcesses` | {'int': 3667} |
| `unrecognizedNodePssKb` | {'int': 3667} |
| `unrecognizedOtherPssKb` | {'int': 3667} |
| `webBotAuthPssKb` | {'int': 3667} |
| `websockifyPssKb` | {'int': 3667} |
| `windowRouterPssKb` | {'int': 3667} |
| `x11vncPssKb` | {'int': 3667} |
| `xfcePanelPssKb` | {'int': 3667} |
| `xfwm4PssKb` | {'int': 3667} |
| `xvfbPssKb` | {'int': 3667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 766} |
| `kind` | {'str': 766} |
| `source` | {'str': 766} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
