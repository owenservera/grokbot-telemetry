# sandbox_telemetry_parse — 2027-01-01 01:00:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5443618 lines=7765
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3512 |
| `process_role_sample` | 3512 |
| `store_fuse_start` | 729 |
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
| `chromeBrowserPssKb` | {'int': 3512} |
| `chromeGpuPssKb` | {'int': 3512} |
| `chromeOtherPssKb` | {'int': 3512} |
| `chromeProcesses` | {'int': 3512} |
| `chromeProfiles` | {'int': 3512} |
| `chromeRendererMaxPssKb` | {'int': 3512} |
| `chromeRendererPssKb` | {'int': 3512} |
| `chromeRenderers` | {'int': 3512} |
| `chromeTabs` | {'int': 3512} |
| `chromeTabsProbedProfiles` | {'int': 3512} |
| `chromeUtilityPssKb` | {'int': 3512} |
| `desktopPssKb` | {'int': 3512} |
| `hostPssKb` | {'int': 3512} |
| `initMode` | {'str': 3512} |
| `kind` | {'str': 3512} |
| `memAvailableKb` | {'int': 3512} |
| `memTotalKb` | {'int': 3512} |
| `memoryTuning` | {'bool': 3512} |
| `otherPssKb` | {'int': 3512} |
| `processes` | {'int': 3512} |
| `pssFallbackProcesses` | {'int': 3512} |
| `pssShmemKb` | {'int': 3512} |
| `shmemKb` | {'int': 3512} |
| `systemdProcesses` | {'int': 3512} |
| `systemdPssKb` | {'int': 3512} |
| `tmpfsDevShmKb` | {'int': 3512} |
| `tmpfsOtherKb` | {'int': 3512} |
| `tmpfsRunKb` | {'int': 3512} |
| `tmpfsRunUserKb` | {'int': 3512} |
| `tmpfsTailnetKb` | {'int': 3512} |
| `tmpfsTotalUsedKb` | {'int': 3512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3512} |
| `boundedLogPssKb` | {'int': 3512} |
| `boxNodeOtherPssKb` | {'int': 3512} |
| `boxSystemPssKb` | {'int': 3512} |
| `cookiePersistPssKb` | {'int': 3512} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3512} |
| `desktopOtherPssKb` | {'int': 3512} |
| `egressTunnelPssKb` | {'int': 3512} |
| `execDaemonPrimaryPssKb` | {'int': 3512} |
| `execDaemonWindowProcesses` | {'int': 3512} |
| `execDaemonWindowPssKb` | {'int': 3512} |
| `exitWatchPssKb` | {'int': 3512} |
| `kind` | {'str': 3512} |
| `memoryTuning` | {'bool': 3512} |
| `memoryWatchPssKb` | {'int': 3512} |
| `picomPssKb` | {'int': 3512} |
| `playwrightServerPssKb` | {'int': 3512} |
| `playwrightWorkerPssKb` | {'int': 3512} |
| `sandHostPssKb` | {'int': 3512} |
| `sessionSyncPssKb` | {'int': 3512} |
| `storeFusePssKb` | {'int': 3512} |
| `supervisorPssKb` | {'int': 3512} |
| `systemdJournaldPssKb` | {'int': 3512} |
| `systemdOtherPssKb` | {'int': 3512} |
| `trustAnchorsPssKb` | {'int': 3512} |
| `uaGovernorPssKb` | {'int': 3512} |
| `unrecognizedNodeProcesses` | {'int': 3512} |
| `unrecognizedNodePssKb` | {'int': 3512} |
| `unrecognizedOtherPssKb` | {'int': 3512} |
| `webBotAuthPssKb` | {'int': 3512} |
| `websockifyPssKb` | {'int': 3512} |
| `windowRouterPssKb` | {'int': 3512} |
| `x11vncPssKb` | {'int': 3512} |
| `xfcePanelPssKb` | {'int': 3512} |
| `xfwm4PssKb` | {'int': 3512} |
| `xvfbPssKb` | {'int': 3512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 729} |
| `kind` | {'str': 729} |
| `source` | {'str': 729} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
