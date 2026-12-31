# sandbox_telemetry_parse — 2027-01-01 00:20:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5409429 lines=7715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3490 |
| `process_role_sample` | 3490 |
| `store_fuse_start` | 723 |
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
| `chromeBrowserPssKb` | {'int': 3490} |
| `chromeGpuPssKb` | {'int': 3490} |
| `chromeOtherPssKb` | {'int': 3490} |
| `chromeProcesses` | {'int': 3490} |
| `chromeProfiles` | {'int': 3490} |
| `chromeRendererMaxPssKb` | {'int': 3490} |
| `chromeRendererPssKb` | {'int': 3490} |
| `chromeRenderers` | {'int': 3490} |
| `chromeTabs` | {'int': 3490} |
| `chromeTabsProbedProfiles` | {'int': 3490} |
| `chromeUtilityPssKb` | {'int': 3490} |
| `desktopPssKb` | {'int': 3490} |
| `hostPssKb` | {'int': 3490} |
| `initMode` | {'str': 3490} |
| `kind` | {'str': 3490} |
| `memAvailableKb` | {'int': 3490} |
| `memTotalKb` | {'int': 3490} |
| `memoryTuning` | {'bool': 3490} |
| `otherPssKb` | {'int': 3490} |
| `processes` | {'int': 3490} |
| `pssFallbackProcesses` | {'int': 3490} |
| `pssShmemKb` | {'int': 3490} |
| `shmemKb` | {'int': 3490} |
| `systemdProcesses` | {'int': 3490} |
| `systemdPssKb` | {'int': 3490} |
| `tmpfsDevShmKb` | {'int': 3490} |
| `tmpfsOtherKb` | {'int': 3490} |
| `tmpfsRunKb` | {'int': 3490} |
| `tmpfsRunUserKb` | {'int': 3490} |
| `tmpfsTailnetKb` | {'int': 3490} |
| `tmpfsTotalUsedKb` | {'int': 3490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3490} |
| `boundedLogPssKb` | {'int': 3490} |
| `boxNodeOtherPssKb` | {'int': 3490} |
| `boxSystemPssKb` | {'int': 3490} |
| `cookiePersistPssKb` | {'int': 3490} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3490} |
| `desktopOtherPssKb` | {'int': 3490} |
| `egressTunnelPssKb` | {'int': 3490} |
| `execDaemonPrimaryPssKb` | {'int': 3490} |
| `execDaemonWindowProcesses` | {'int': 3490} |
| `execDaemonWindowPssKb` | {'int': 3490} |
| `exitWatchPssKb` | {'int': 3490} |
| `kind` | {'str': 3490} |
| `memoryTuning` | {'bool': 3490} |
| `memoryWatchPssKb` | {'int': 3490} |
| `picomPssKb` | {'int': 3490} |
| `playwrightServerPssKb` | {'int': 3490} |
| `playwrightWorkerPssKb` | {'int': 3490} |
| `sandHostPssKb` | {'int': 3490} |
| `sessionSyncPssKb` | {'int': 3490} |
| `storeFusePssKb` | {'int': 3490} |
| `supervisorPssKb` | {'int': 3490} |
| `systemdJournaldPssKb` | {'int': 3490} |
| `systemdOtherPssKb` | {'int': 3490} |
| `trustAnchorsPssKb` | {'int': 3490} |
| `uaGovernorPssKb` | {'int': 3490} |
| `unrecognizedNodeProcesses` | {'int': 3490} |
| `unrecognizedNodePssKb` | {'int': 3490} |
| `unrecognizedOtherPssKb` | {'int': 3490} |
| `webBotAuthPssKb` | {'int': 3490} |
| `websockifyPssKb` | {'int': 3490} |
| `windowRouterPssKb` | {'int': 3490} |
| `x11vncPssKb` | {'int': 3490} |
| `xfcePanelPssKb` | {'int': 3490} |
| `xfwm4PssKb` | {'int': 3490} |
| `xvfbPssKb` | {'int': 3490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 723} |
| `kind` | {'str': 723} |
| `source` | {'str': 723} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
