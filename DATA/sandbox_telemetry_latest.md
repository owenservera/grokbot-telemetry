# sandbox_telemetry_parse — 2027-01-01 00:29:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5420246 lines=7730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3497 |
| `process_role_sample` | 3497 |
| `store_fuse_start` | 724 |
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
| `chromeBrowserPssKb` | {'int': 3497} |
| `chromeGpuPssKb` | {'int': 3497} |
| `chromeOtherPssKb` | {'int': 3497} |
| `chromeProcesses` | {'int': 3497} |
| `chromeProfiles` | {'int': 3497} |
| `chromeRendererMaxPssKb` | {'int': 3497} |
| `chromeRendererPssKb` | {'int': 3497} |
| `chromeRenderers` | {'int': 3497} |
| `chromeTabs` | {'int': 3497} |
| `chromeTabsProbedProfiles` | {'int': 3497} |
| `chromeUtilityPssKb` | {'int': 3497} |
| `desktopPssKb` | {'int': 3497} |
| `hostPssKb` | {'int': 3497} |
| `initMode` | {'str': 3497} |
| `kind` | {'str': 3497} |
| `memAvailableKb` | {'int': 3497} |
| `memTotalKb` | {'int': 3497} |
| `memoryTuning` | {'bool': 3497} |
| `otherPssKb` | {'int': 3497} |
| `processes` | {'int': 3497} |
| `pssFallbackProcesses` | {'int': 3497} |
| `pssShmemKb` | {'int': 3497} |
| `shmemKb` | {'int': 3497} |
| `systemdProcesses` | {'int': 3497} |
| `systemdPssKb` | {'int': 3497} |
| `tmpfsDevShmKb` | {'int': 3497} |
| `tmpfsOtherKb` | {'int': 3497} |
| `tmpfsRunKb` | {'int': 3497} |
| `tmpfsRunUserKb` | {'int': 3497} |
| `tmpfsTailnetKb` | {'int': 3497} |
| `tmpfsTotalUsedKb` | {'int': 3497} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3497} |
| `boundedLogPssKb` | {'int': 3497} |
| `boxNodeOtherPssKb` | {'int': 3497} |
| `boxSystemPssKb` | {'int': 3497} |
| `cookiePersistPssKb` | {'int': 3497} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3497} |
| `desktopOtherPssKb` | {'int': 3497} |
| `egressTunnelPssKb` | {'int': 3497} |
| `execDaemonPrimaryPssKb` | {'int': 3497} |
| `execDaemonWindowProcesses` | {'int': 3497} |
| `execDaemonWindowPssKb` | {'int': 3497} |
| `exitWatchPssKb` | {'int': 3497} |
| `kind` | {'str': 3497} |
| `memoryTuning` | {'bool': 3497} |
| `memoryWatchPssKb` | {'int': 3497} |
| `picomPssKb` | {'int': 3497} |
| `playwrightServerPssKb` | {'int': 3497} |
| `playwrightWorkerPssKb` | {'int': 3497} |
| `sandHostPssKb` | {'int': 3497} |
| `sessionSyncPssKb` | {'int': 3497} |
| `storeFusePssKb` | {'int': 3497} |
| `supervisorPssKb` | {'int': 3497} |
| `systemdJournaldPssKb` | {'int': 3497} |
| `systemdOtherPssKb` | {'int': 3497} |
| `trustAnchorsPssKb` | {'int': 3497} |
| `uaGovernorPssKb` | {'int': 3497} |
| `unrecognizedNodeProcesses` | {'int': 3497} |
| `unrecognizedNodePssKb` | {'int': 3497} |
| `unrecognizedOtherPssKb` | {'int': 3497} |
| `webBotAuthPssKb` | {'int': 3497} |
| `websockifyPssKb` | {'int': 3497} |
| `windowRouterPssKb` | {'int': 3497} |
| `x11vncPssKb` | {'int': 3497} |
| `xfcePanelPssKb` | {'int': 3497} |
| `xfwm4PssKb` | {'int': 3497} |
| `xvfbPssKb` | {'int': 3497} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 724} |
| `kind` | {'str': 724} |
| `source` | {'str': 724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3497 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
