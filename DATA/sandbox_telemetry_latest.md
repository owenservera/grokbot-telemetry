# sandbox_telemetry_parse — 2027-01-01 04:57:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5699780 lines=8135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3677 |
| `process_role_sample` | 3677 |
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
| `chromeBrowserPssKb` | {'int': 3677} |
| `chromeGpuPssKb` | {'int': 3677} |
| `chromeOtherPssKb` | {'int': 3677} |
| `chromeProcesses` | {'int': 3677} |
| `chromeProfiles` | {'int': 3677} |
| `chromeRendererMaxPssKb` | {'int': 3677} |
| `chromeRendererPssKb` | {'int': 3677} |
| `chromeRenderers` | {'int': 3677} |
| `chromeTabs` | {'int': 3677} |
| `chromeTabsProbedProfiles` | {'int': 3677} |
| `chromeUtilityPssKb` | {'int': 3677} |
| `desktopPssKb` | {'int': 3677} |
| `hostPssKb` | {'int': 3677} |
| `initMode` | {'str': 3677} |
| `kind` | {'str': 3677} |
| `memAvailableKb` | {'int': 3677} |
| `memTotalKb` | {'int': 3677} |
| `memoryTuning` | {'bool': 3677} |
| `otherPssKb` | {'int': 3677} |
| `processes` | {'int': 3677} |
| `pssFallbackProcesses` | {'int': 3677} |
| `pssShmemKb` | {'int': 3677} |
| `shmemKb` | {'int': 3677} |
| `systemdProcesses` | {'int': 3677} |
| `systemdPssKb` | {'int': 3677} |
| `tmpfsDevShmKb` | {'int': 3677} |
| `tmpfsOtherKb` | {'int': 3677} |
| `tmpfsRunKb` | {'int': 3677} |
| `tmpfsRunUserKb` | {'int': 3677} |
| `tmpfsTailnetKb` | {'int': 3677} |
| `tmpfsTotalUsedKb` | {'int': 3677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3677} |
| `boundedLogPssKb` | {'int': 3677} |
| `boxNodeOtherPssKb` | {'int': 3677} |
| `boxSystemPssKb` | {'int': 3677} |
| `cookiePersistPssKb` | {'int': 3677} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3677} |
| `desktopOtherPssKb` | {'int': 3677} |
| `egressTunnelPssKb` | {'int': 3677} |
| `execDaemonPrimaryPssKb` | {'int': 3677} |
| `execDaemonWindowProcesses` | {'int': 3677} |
| `execDaemonWindowPssKb` | {'int': 3677} |
| `exitWatchPssKb` | {'int': 3677} |
| `kind` | {'str': 3677} |
| `memoryTuning` | {'bool': 3677} |
| `memoryWatchPssKb` | {'int': 3677} |
| `picomPssKb` | {'int': 3677} |
| `playwrightServerPssKb` | {'int': 3677} |
| `playwrightWorkerPssKb` | {'int': 3677} |
| `sandHostPssKb` | {'int': 3677} |
| `sessionSyncPssKb` | {'int': 3677} |
| `storeFusePssKb` | {'int': 3677} |
| `supervisorPssKb` | {'int': 3677} |
| `systemdJournaldPssKb` | {'int': 3677} |
| `systemdOtherPssKb` | {'int': 3677} |
| `trustAnchorsPssKb` | {'int': 3677} |
| `uaGovernorPssKb` | {'int': 3677} |
| `unrecognizedNodeProcesses` | {'int': 3677} |
| `unrecognizedNodePssKb` | {'int': 3677} |
| `unrecognizedOtherPssKb` | {'int': 3677} |
| `webBotAuthPssKb` | {'int': 3677} |
| `websockifyPssKb` | {'int': 3677} |
| `windowRouterPssKb` | {'int': 3677} |
| `x11vncPssKb` | {'int': 3677} |
| `xfcePanelPssKb` | {'int': 3677} |
| `xfwm4PssKb` | {'int': 3677} |
| `xvfbPssKb` | {'int': 3677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 769} |
| `kind` | {'str': 769} |
| `source` | {'str': 769} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
