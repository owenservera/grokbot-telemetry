# sandbox_telemetry_parse — 2026-12-31 03:21:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4056814 lines=5773
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2618 |
| `process_role_sample` | 2618 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2618} |
| `chromeGpuPssKb` | {'int': 2618} |
| `chromeOtherPssKb` | {'int': 2618} |
| `chromeProcesses` | {'int': 2618} |
| `chromeProfiles` | {'int': 2618} |
| `chromeRendererMaxPssKb` | {'int': 2618} |
| `chromeRendererPssKb` | {'int': 2618} |
| `chromeRenderers` | {'int': 2618} |
| `chromeTabs` | {'int': 2618} |
| `chromeTabsProbedProfiles` | {'int': 2618} |
| `chromeUtilityPssKb` | {'int': 2618} |
| `desktopPssKb` | {'int': 2618} |
| `hostPssKb` | {'int': 2618} |
| `initMode` | {'str': 2618} |
| `kind` | {'str': 2618} |
| `memAvailableKb` | {'int': 2618} |
| `memTotalKb` | {'int': 2618} |
| `memoryTuning` | {'bool': 2618} |
| `otherPssKb` | {'int': 2618} |
| `processes` | {'int': 2618} |
| `pssFallbackProcesses` | {'int': 2618} |
| `pssShmemKb` | {'int': 2618} |
| `shmemKb` | {'int': 2618} |
| `systemdProcesses` | {'int': 2618} |
| `systemdPssKb` | {'int': 2618} |
| `tmpfsDevShmKb` | {'int': 2618} |
| `tmpfsOtherKb` | {'int': 2618} |
| `tmpfsRunKb` | {'int': 2618} |
| `tmpfsRunUserKb` | {'int': 2618} |
| `tmpfsTailnetKb` | {'int': 2618} |
| `tmpfsTotalUsedKb` | {'int': 2618} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2618} |
| `boundedLogPssKb` | {'int': 2618} |
| `boxNodeOtherPssKb` | {'int': 2618} |
| `boxSystemPssKb` | {'int': 2618} |
| `cookiePersistPssKb` | {'int': 2618} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2618} |
| `desktopOtherPssKb` | {'int': 2618} |
| `egressTunnelPssKb` | {'int': 2618} |
| `execDaemonPrimaryPssKb` | {'int': 2618} |
| `execDaemonWindowProcesses` | {'int': 2618} |
| `execDaemonWindowPssKb` | {'int': 2618} |
| `exitWatchPssKb` | {'int': 2618} |
| `kind` | {'str': 2618} |
| `memoryTuning` | {'bool': 2618} |
| `memoryWatchPssKb` | {'int': 2618} |
| `picomPssKb` | {'int': 2618} |
| `playwrightServerPssKb` | {'int': 2618} |
| `playwrightWorkerPssKb` | {'int': 2618} |
| `sandHostPssKb` | {'int': 2618} |
| `sessionSyncPssKb` | {'int': 2618} |
| `storeFusePssKb` | {'int': 2618} |
| `supervisorPssKb` | {'int': 2618} |
| `systemdJournaldPssKb` | {'int': 2618} |
| `systemdOtherPssKb` | {'int': 2618} |
| `trustAnchorsPssKb` | {'int': 2618} |
| `uaGovernorPssKb` | {'int': 2618} |
| `unrecognizedNodeProcesses` | {'int': 2618} |
| `unrecognizedNodePssKb` | {'int': 2618} |
| `unrecognizedOtherPssKb` | {'int': 2618} |
| `webBotAuthPssKb` | {'int': 2618} |
| `websockifyPssKb` | {'int': 2618} |
| `windowRouterPssKb` | {'int': 2618} |
| `x11vncPssKb` | {'int': 2618} |
| `xfcePanelPssKb` | {'int': 2618} |
| `xfwm4PssKb` | {'int': 2618} |
| `xvfbPssKb` | {'int': 2618} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2618 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
