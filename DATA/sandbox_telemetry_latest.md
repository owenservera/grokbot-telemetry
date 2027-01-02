# sandbox_telemetry_parse — 2027-01-02 08:30:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7472546 lines=10677
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4820 |
| `process_role_sample` | 4820 |
| `store_fuse_start` | 1025 |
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
| `chromeBrowserPssKb` | {'int': 4820} |
| `chromeGpuPssKb` | {'int': 4820} |
| `chromeOtherPssKb` | {'int': 4820} |
| `chromeProcesses` | {'int': 4820} |
| `chromeProfiles` | {'int': 4820} |
| `chromeRendererMaxPssKb` | {'int': 4820} |
| `chromeRendererPssKb` | {'int': 4820} |
| `chromeRenderers` | {'int': 4820} |
| `chromeTabs` | {'int': 4820} |
| `chromeTabsProbedProfiles` | {'int': 4820} |
| `chromeUtilityPssKb` | {'int': 4820} |
| `desktopPssKb` | {'int': 4820} |
| `hostPssKb` | {'int': 4820} |
| `initMode` | {'str': 4820} |
| `kind` | {'str': 4820} |
| `memAvailableKb` | {'int': 4820} |
| `memTotalKb` | {'int': 4820} |
| `memoryTuning` | {'bool': 4820} |
| `otherPssKb` | {'int': 4820} |
| `processes` | {'int': 4820} |
| `pssFallbackProcesses` | {'int': 4820} |
| `pssShmemKb` | {'int': 4820} |
| `shmemKb` | {'int': 4820} |
| `systemdProcesses` | {'int': 4820} |
| `systemdPssKb` | {'int': 4820} |
| `tmpfsDevShmKb` | {'int': 4820} |
| `tmpfsOtherKb` | {'int': 4820} |
| `tmpfsRunKb` | {'int': 4820} |
| `tmpfsRunUserKb` | {'int': 4820} |
| `tmpfsTailnetKb` | {'int': 4820} |
| `tmpfsTotalUsedKb` | {'int': 4820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4820} |
| `boundedLogPssKb` | {'int': 4820} |
| `boxNodeOtherPssKb` | {'int': 4820} |
| `boxSystemPssKb` | {'int': 4820} |
| `cookiePersistPssKb` | {'int': 4820} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4820} |
| `desktopOtherPssKb` | {'int': 4820} |
| `egressTunnelPssKb` | {'int': 4820} |
| `execDaemonPrimaryPssKb` | {'int': 4820} |
| `execDaemonWindowProcesses` | {'int': 4820} |
| `execDaemonWindowPssKb` | {'int': 4820} |
| `exitWatchPssKb` | {'int': 4820} |
| `kind` | {'str': 4820} |
| `memoryTuning` | {'bool': 4820} |
| `memoryWatchPssKb` | {'int': 4820} |
| `picomPssKb` | {'int': 4820} |
| `playwrightServerPssKb` | {'int': 4820} |
| `playwrightWorkerPssKb` | {'int': 4820} |
| `sandHostPssKb` | {'int': 4820} |
| `sessionSyncPssKb` | {'int': 4820} |
| `storeFusePssKb` | {'int': 4820} |
| `supervisorPssKb` | {'int': 4820} |
| `systemdJournaldPssKb` | {'int': 4820} |
| `systemdOtherPssKb` | {'int': 4820} |
| `trustAnchorsPssKb` | {'int': 4820} |
| `uaGovernorPssKb` | {'int': 4820} |
| `unrecognizedNodeProcesses` | {'int': 4820} |
| `unrecognizedNodePssKb` | {'int': 4820} |
| `unrecognizedOtherPssKb` | {'int': 4820} |
| `webBotAuthPssKb` | {'int': 4820} |
| `websockifyPssKb` | {'int': 4820} |
| `windowRouterPssKb` | {'int': 4820} |
| `x11vncPssKb` | {'int': 4820} |
| `xfcePanelPssKb` | {'int': 4820} |
| `xfwm4PssKb` | {'int': 4820} |
| `xvfbPssKb` | {'int': 4820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1025} |
| `kind` | {'str': 1025} |
| `source` | {'str': 1025} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
