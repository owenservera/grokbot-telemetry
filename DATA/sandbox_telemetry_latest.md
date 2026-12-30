# sandbox_telemetry_parse — 2026-12-30 10:37:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2975641 lines=4222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1921 |
| `process_role_sample` | 1921 |
| `store_fuse_start` | 372 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1921} |
| `chromeGpuPssKb` | {'int': 1921} |
| `chromeOtherPssKb` | {'int': 1921} |
| `chromeProcesses` | {'int': 1921} |
| `chromeProfiles` | {'int': 1921} |
| `chromeRendererMaxPssKb` | {'int': 1921} |
| `chromeRendererPssKb` | {'int': 1921} |
| `chromeRenderers` | {'int': 1921} |
| `chromeTabs` | {'int': 1921} |
| `chromeTabsProbedProfiles` | {'int': 1921} |
| `chromeUtilityPssKb` | {'int': 1921} |
| `desktopPssKb` | {'int': 1921} |
| `hostPssKb` | {'int': 1921} |
| `initMode` | {'str': 1921} |
| `kind` | {'str': 1921} |
| `memAvailableKb` | {'int': 1921} |
| `memTotalKb` | {'int': 1921} |
| `memoryTuning` | {'bool': 1921} |
| `otherPssKb` | {'int': 1921} |
| `processes` | {'int': 1921} |
| `pssFallbackProcesses` | {'int': 1921} |
| `pssShmemKb` | {'int': 1921} |
| `shmemKb` | {'int': 1921} |
| `systemdProcesses` | {'int': 1921} |
| `systemdPssKb` | {'int': 1921} |
| `tmpfsDevShmKb` | {'int': 1921} |
| `tmpfsOtherKb` | {'int': 1921} |
| `tmpfsRunKb` | {'int': 1921} |
| `tmpfsRunUserKb` | {'int': 1921} |
| `tmpfsTailnetKb` | {'int': 1921} |
| `tmpfsTotalUsedKb` | {'int': 1921} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1921} |
| `boundedLogPssKb` | {'int': 1921} |
| `boxNodeOtherPssKb` | {'int': 1921} |
| `boxSystemPssKb` | {'int': 1921} |
| `cookiePersistPssKb` | {'int': 1921} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1921} |
| `desktopOtherPssKb` | {'int': 1921} |
| `egressTunnelPssKb` | {'int': 1921} |
| `execDaemonPrimaryPssKb` | {'int': 1921} |
| `execDaemonWindowProcesses` | {'int': 1921} |
| `execDaemonWindowPssKb` | {'int': 1921} |
| `exitWatchPssKb` | {'int': 1921} |
| `kind` | {'str': 1921} |
| `memoryTuning` | {'bool': 1921} |
| `memoryWatchPssKb` | {'int': 1921} |
| `picomPssKb` | {'int': 1921} |
| `playwrightServerPssKb` | {'int': 1921} |
| `playwrightWorkerPssKb` | {'int': 1921} |
| `sandHostPssKb` | {'int': 1921} |
| `sessionSyncPssKb` | {'int': 1921} |
| `storeFusePssKb` | {'int': 1921} |
| `supervisorPssKb` | {'int': 1921} |
| `systemdJournaldPssKb` | {'int': 1921} |
| `systemdOtherPssKb` | {'int': 1921} |
| `trustAnchorsPssKb` | {'int': 1921} |
| `uaGovernorPssKb` | {'int': 1921} |
| `unrecognizedNodeProcesses` | {'int': 1921} |
| `unrecognizedNodePssKb` | {'int': 1921} |
| `unrecognizedOtherPssKb` | {'int': 1921} |
| `webBotAuthPssKb` | {'int': 1921} |
| `websockifyPssKb` | {'int': 1921} |
| `windowRouterPssKb` | {'int': 1921} |
| `x11vncPssKb` | {'int': 1921} |
| `xfcePanelPssKb` | {'int': 1921} |
| `xfwm4PssKb` | {'int': 1921} |
| `xvfbPssKb` | {'int': 1921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 372} |
| `kind` | {'str': 372} |
| `source` | {'str': 372} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1921 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
