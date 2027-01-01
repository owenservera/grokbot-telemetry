# sandbox_telemetry_parse — 2027-01-01 03:29:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5608180 lines=8003
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3618 |
| `process_role_sample` | 3618 |
| `store_fuse_start` | 755 |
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
| `chromeBrowserPssKb` | {'int': 3618} |
| `chromeGpuPssKb` | {'int': 3618} |
| `chromeOtherPssKb` | {'int': 3618} |
| `chromeProcesses` | {'int': 3618} |
| `chromeProfiles` | {'int': 3618} |
| `chromeRendererMaxPssKb` | {'int': 3618} |
| `chromeRendererPssKb` | {'int': 3618} |
| `chromeRenderers` | {'int': 3618} |
| `chromeTabs` | {'int': 3618} |
| `chromeTabsProbedProfiles` | {'int': 3618} |
| `chromeUtilityPssKb` | {'int': 3618} |
| `desktopPssKb` | {'int': 3618} |
| `hostPssKb` | {'int': 3618} |
| `initMode` | {'str': 3618} |
| `kind` | {'str': 3618} |
| `memAvailableKb` | {'int': 3618} |
| `memTotalKb` | {'int': 3618} |
| `memoryTuning` | {'bool': 3618} |
| `otherPssKb` | {'int': 3618} |
| `processes` | {'int': 3618} |
| `pssFallbackProcesses` | {'int': 3618} |
| `pssShmemKb` | {'int': 3618} |
| `shmemKb` | {'int': 3618} |
| `systemdProcesses` | {'int': 3618} |
| `systemdPssKb` | {'int': 3618} |
| `tmpfsDevShmKb` | {'int': 3618} |
| `tmpfsOtherKb` | {'int': 3618} |
| `tmpfsRunKb` | {'int': 3618} |
| `tmpfsRunUserKb` | {'int': 3618} |
| `tmpfsTailnetKb` | {'int': 3618} |
| `tmpfsTotalUsedKb` | {'int': 3618} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3618} |
| `boundedLogPssKb` | {'int': 3618} |
| `boxNodeOtherPssKb` | {'int': 3618} |
| `boxSystemPssKb` | {'int': 3618} |
| `cookiePersistPssKb` | {'int': 3618} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3618} |
| `desktopOtherPssKb` | {'int': 3618} |
| `egressTunnelPssKb` | {'int': 3618} |
| `execDaemonPrimaryPssKb` | {'int': 3618} |
| `execDaemonWindowProcesses` | {'int': 3618} |
| `execDaemonWindowPssKb` | {'int': 3618} |
| `exitWatchPssKb` | {'int': 3618} |
| `kind` | {'str': 3618} |
| `memoryTuning` | {'bool': 3618} |
| `memoryWatchPssKb` | {'int': 3618} |
| `picomPssKb` | {'int': 3618} |
| `playwrightServerPssKb` | {'int': 3618} |
| `playwrightWorkerPssKb` | {'int': 3618} |
| `sandHostPssKb` | {'int': 3618} |
| `sessionSyncPssKb` | {'int': 3618} |
| `storeFusePssKb` | {'int': 3618} |
| `supervisorPssKb` | {'int': 3618} |
| `systemdJournaldPssKb` | {'int': 3618} |
| `systemdOtherPssKb` | {'int': 3618} |
| `trustAnchorsPssKb` | {'int': 3618} |
| `uaGovernorPssKb` | {'int': 3618} |
| `unrecognizedNodeProcesses` | {'int': 3618} |
| `unrecognizedNodePssKb` | {'int': 3618} |
| `unrecognizedOtherPssKb` | {'int': 3618} |
| `webBotAuthPssKb` | {'int': 3618} |
| `websockifyPssKb` | {'int': 3618} |
| `windowRouterPssKb` | {'int': 3618} |
| `x11vncPssKb` | {'int': 3618} |
| `xfcePanelPssKb` | {'int': 3618} |
| `xfwm4PssKb` | {'int': 3618} |
| `xvfbPssKb` | {'int': 3618} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 755} |
| `kind` | {'str': 755} |
| `source` | {'str': 755} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3618 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
