# sandbox_telemetry_parse — 2026-12-30 03:03:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2452537 lines=3485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1583 |
| `process_role_sample` | 1583 |
| `store_fuse_start` | 311 |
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
| `chromeBrowserPssKb` | {'int': 1583} |
| `chromeGpuPssKb` | {'int': 1583} |
| `chromeOtherPssKb` | {'int': 1583} |
| `chromeProcesses` | {'int': 1583} |
| `chromeProfiles` | {'int': 1583} |
| `chromeRendererMaxPssKb` | {'int': 1583} |
| `chromeRendererPssKb` | {'int': 1583} |
| `chromeRenderers` | {'int': 1583} |
| `chromeTabs` | {'int': 1583} |
| `chromeTabsProbedProfiles` | {'int': 1583} |
| `chromeUtilityPssKb` | {'int': 1583} |
| `desktopPssKb` | {'int': 1583} |
| `hostPssKb` | {'int': 1583} |
| `initMode` | {'str': 1583} |
| `kind` | {'str': 1583} |
| `memAvailableKb` | {'int': 1583} |
| `memTotalKb` | {'int': 1583} |
| `memoryTuning` | {'bool': 1583} |
| `otherPssKb` | {'int': 1583} |
| `processes` | {'int': 1583} |
| `pssFallbackProcesses` | {'int': 1583} |
| `pssShmemKb` | {'int': 1583} |
| `shmemKb` | {'int': 1583} |
| `systemdProcesses` | {'int': 1583} |
| `systemdPssKb` | {'int': 1583} |
| `tmpfsDevShmKb` | {'int': 1583} |
| `tmpfsOtherKb` | {'int': 1583} |
| `tmpfsRunKb` | {'int': 1583} |
| `tmpfsRunUserKb` | {'int': 1583} |
| `tmpfsTailnetKb` | {'int': 1583} |
| `tmpfsTotalUsedKb` | {'int': 1583} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1583} |
| `boundedLogPssKb` | {'int': 1583} |
| `boxNodeOtherPssKb` | {'int': 1583} |
| `boxSystemPssKb` | {'int': 1583} |
| `cookiePersistPssKb` | {'int': 1583} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1583} |
| `desktopOtherPssKb` | {'int': 1583} |
| `egressTunnelPssKb` | {'int': 1583} |
| `execDaemonPrimaryPssKb` | {'int': 1583} |
| `execDaemonWindowProcesses` | {'int': 1583} |
| `execDaemonWindowPssKb` | {'int': 1583} |
| `exitWatchPssKb` | {'int': 1583} |
| `kind` | {'str': 1583} |
| `memoryTuning` | {'bool': 1583} |
| `memoryWatchPssKb` | {'int': 1583} |
| `picomPssKb` | {'int': 1583} |
| `playwrightServerPssKb` | {'int': 1583} |
| `playwrightWorkerPssKb` | {'int': 1583} |
| `sandHostPssKb` | {'int': 1583} |
| `sessionSyncPssKb` | {'int': 1583} |
| `storeFusePssKb` | {'int': 1583} |
| `supervisorPssKb` | {'int': 1583} |
| `systemdJournaldPssKb` | {'int': 1583} |
| `systemdOtherPssKb` | {'int': 1583} |
| `trustAnchorsPssKb` | {'int': 1583} |
| `uaGovernorPssKb` | {'int': 1583} |
| `unrecognizedNodeProcesses` | {'int': 1583} |
| `unrecognizedNodePssKb` | {'int': 1583} |
| `unrecognizedOtherPssKb` | {'int': 1583} |
| `webBotAuthPssKb` | {'int': 1583} |
| `websockifyPssKb` | {'int': 1583} |
| `windowRouterPssKb` | {'int': 1583} |
| `x11vncPssKb` | {'int': 1583} |
| `xfcePanelPssKb` | {'int': 1583} |
| `xfwm4PssKb` | {'int': 1583} |
| `xvfbPssKb` | {'int': 1583} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 311} |
| `kind` | {'str': 311} |
| `source` | {'str': 311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1583 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
