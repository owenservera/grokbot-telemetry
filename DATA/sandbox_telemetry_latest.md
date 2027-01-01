# sandbox_telemetry_parse — 2027-01-01 04:57:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5698246 lines=8133
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3676 |
| `process_role_sample` | 3676 |
| `store_fuse_start` | 769 |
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
| `chromeBrowserPssKb` | {'int': 3676} |
| `chromeGpuPssKb` | {'int': 3676} |
| `chromeOtherPssKb` | {'int': 3676} |
| `chromeProcesses` | {'int': 3676} |
| `chromeProfiles` | {'int': 3676} |
| `chromeRendererMaxPssKb` | {'int': 3676} |
| `chromeRendererPssKb` | {'int': 3676} |
| `chromeRenderers` | {'int': 3676} |
| `chromeTabs` | {'int': 3676} |
| `chromeTabsProbedProfiles` | {'int': 3676} |
| `chromeUtilityPssKb` | {'int': 3676} |
| `desktopPssKb` | {'int': 3676} |
| `hostPssKb` | {'int': 3676} |
| `initMode` | {'str': 3676} |
| `kind` | {'str': 3676} |
| `memAvailableKb` | {'int': 3676} |
| `memTotalKb` | {'int': 3676} |
| `memoryTuning` | {'bool': 3676} |
| `otherPssKb` | {'int': 3676} |
| `processes` | {'int': 3676} |
| `pssFallbackProcesses` | {'int': 3676} |
| `pssShmemKb` | {'int': 3676} |
| `shmemKb` | {'int': 3676} |
| `systemdProcesses` | {'int': 3676} |
| `systemdPssKb` | {'int': 3676} |
| `tmpfsDevShmKb` | {'int': 3676} |
| `tmpfsOtherKb` | {'int': 3676} |
| `tmpfsRunKb` | {'int': 3676} |
| `tmpfsRunUserKb` | {'int': 3676} |
| `tmpfsTailnetKb` | {'int': 3676} |
| `tmpfsTotalUsedKb` | {'int': 3676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3676} |
| `boundedLogPssKb` | {'int': 3676} |
| `boxNodeOtherPssKb` | {'int': 3676} |
| `boxSystemPssKb` | {'int': 3676} |
| `cookiePersistPssKb` | {'int': 3676} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3676} |
| `desktopOtherPssKb` | {'int': 3676} |
| `egressTunnelPssKb` | {'int': 3676} |
| `execDaemonPrimaryPssKb` | {'int': 3676} |
| `execDaemonWindowProcesses` | {'int': 3676} |
| `execDaemonWindowPssKb` | {'int': 3676} |
| `exitWatchPssKb` | {'int': 3676} |
| `kind` | {'str': 3676} |
| `memoryTuning` | {'bool': 3676} |
| `memoryWatchPssKb` | {'int': 3676} |
| `picomPssKb` | {'int': 3676} |
| `playwrightServerPssKb` | {'int': 3676} |
| `playwrightWorkerPssKb` | {'int': 3676} |
| `sandHostPssKb` | {'int': 3676} |
| `sessionSyncPssKb` | {'int': 3676} |
| `storeFusePssKb` | {'int': 3676} |
| `supervisorPssKb` | {'int': 3676} |
| `systemdJournaldPssKb` | {'int': 3676} |
| `systemdOtherPssKb` | {'int': 3676} |
| `trustAnchorsPssKb` | {'int': 3676} |
| `uaGovernorPssKb` | {'int': 3676} |
| `unrecognizedNodeProcesses` | {'int': 3676} |
| `unrecognizedNodePssKb` | {'int': 3676} |
| `unrecognizedOtherPssKb` | {'int': 3676} |
| `webBotAuthPssKb` | {'int': 3676} |
| `websockifyPssKb` | {'int': 3676} |
| `windowRouterPssKb` | {'int': 3676} |
| `x11vncPssKb` | {'int': 3676} |
| `xfcePanelPssKb` | {'int': 3676} |
| `xfwm4PssKb` | {'int': 3676} |
| `xvfbPssKb` | {'int': 3676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 769} |
| `kind` | {'str': 769} |
| `source` | {'str': 769} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
