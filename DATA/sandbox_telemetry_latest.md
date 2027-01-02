# sandbox_telemetry_parse — 2027-01-02 16:53:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8036484 lines=11476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5184 |
| `process_role_sample` | 5184 |
| `store_fuse_start` | 1094 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5184} |
| `chromeGpuPssKb` | {'int': 5184} |
| `chromeOtherPssKb` | {'int': 5184} |
| `chromeProcesses` | {'int': 5184} |
| `chromeProfiles` | {'int': 5184} |
| `chromeRendererMaxPssKb` | {'int': 5184} |
| `chromeRendererPssKb` | {'int': 5184} |
| `chromeRenderers` | {'int': 5184} |
| `chromeTabs` | {'int': 5184} |
| `chromeTabsProbedProfiles` | {'int': 5184} |
| `chromeUtilityPssKb` | {'int': 5184} |
| `desktopPssKb` | {'int': 5184} |
| `hostPssKb` | {'int': 5184} |
| `initMode` | {'str': 5184} |
| `kind` | {'str': 5184} |
| `memAvailableKb` | {'int': 5184} |
| `memTotalKb` | {'int': 5184} |
| `memoryTuning` | {'bool': 5184} |
| `otherPssKb` | {'int': 5184} |
| `processes` | {'int': 5184} |
| `pssFallbackProcesses` | {'int': 5184} |
| `pssShmemKb` | {'int': 5184} |
| `shmemKb` | {'int': 5184} |
| `systemdProcesses` | {'int': 5184} |
| `systemdPssKb` | {'int': 5184} |
| `tmpfsDevShmKb` | {'int': 5184} |
| `tmpfsOtherKb` | {'int': 5184} |
| `tmpfsRunKb` | {'int': 5184} |
| `tmpfsRunUserKb` | {'int': 5184} |
| `tmpfsTailnetKb` | {'int': 5184} |
| `tmpfsTotalUsedKb` | {'int': 5184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5184} |
| `boundedLogPssKb` | {'int': 5184} |
| `boxNodeOtherPssKb` | {'int': 5184} |
| `boxSystemPssKb` | {'int': 5184} |
| `cookiePersistPssKb` | {'int': 5184} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5184} |
| `desktopOtherPssKb` | {'int': 5184} |
| `egressTunnelPssKb` | {'int': 5184} |
| `execDaemonPrimaryPssKb` | {'int': 5184} |
| `execDaemonWindowProcesses` | {'int': 5184} |
| `execDaemonWindowPssKb` | {'int': 5184} |
| `exitWatchPssKb` | {'int': 5184} |
| `kind` | {'str': 5184} |
| `memoryTuning` | {'bool': 5184} |
| `memoryWatchPssKb` | {'int': 5184} |
| `picomPssKb` | {'int': 5184} |
| `playwrightServerPssKb` | {'int': 5184} |
| `playwrightWorkerPssKb` | {'int': 5184} |
| `sandHostPssKb` | {'int': 5184} |
| `sessionSyncPssKb` | {'int': 5184} |
| `storeFusePssKb` | {'int': 5184} |
| `supervisorPssKb` | {'int': 5184} |
| `systemdJournaldPssKb` | {'int': 5184} |
| `systemdOtherPssKb` | {'int': 5184} |
| `trustAnchorsPssKb` | {'int': 5184} |
| `uaGovernorPssKb` | {'int': 5184} |
| `unrecognizedNodeProcesses` | {'int': 5184} |
| `unrecognizedNodePssKb` | {'int': 5184} |
| `unrecognizedOtherPssKb` | {'int': 5184} |
| `webBotAuthPssKb` | {'int': 5184} |
| `websockifyPssKb` | {'int': 5184} |
| `windowRouterPssKb` | {'int': 5184} |
| `x11vncPssKb` | {'int': 5184} |
| `xfcePanelPssKb` | {'int': 5184} |
| `xfwm4PssKb` | {'int': 5184} |
| `xvfbPssKb` | {'int': 5184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
