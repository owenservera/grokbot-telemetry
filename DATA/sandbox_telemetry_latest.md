# sandbox_telemetry_parse — 2026-12-31 10:30:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4515609 lines=6427
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2914 |
| `process_role_sample` | 2914 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2914} |
| `chromeGpuPssKb` | {'int': 2914} |
| `chromeOtherPssKb` | {'int': 2914} |
| `chromeProcesses` | {'int': 2914} |
| `chromeProfiles` | {'int': 2914} |
| `chromeRendererMaxPssKb` | {'int': 2914} |
| `chromeRendererPssKb` | {'int': 2914} |
| `chromeRenderers` | {'int': 2914} |
| `chromeTabs` | {'int': 2914} |
| `chromeTabsProbedProfiles` | {'int': 2914} |
| `chromeUtilityPssKb` | {'int': 2914} |
| `desktopPssKb` | {'int': 2914} |
| `hostPssKb` | {'int': 2914} |
| `initMode` | {'str': 2914} |
| `kind` | {'str': 2914} |
| `memAvailableKb` | {'int': 2914} |
| `memTotalKb` | {'int': 2914} |
| `memoryTuning` | {'bool': 2914} |
| `otherPssKb` | {'int': 2914} |
| `processes` | {'int': 2914} |
| `pssFallbackProcesses` | {'int': 2914} |
| `pssShmemKb` | {'int': 2914} |
| `shmemKb` | {'int': 2914} |
| `systemdProcesses` | {'int': 2914} |
| `systemdPssKb` | {'int': 2914} |
| `tmpfsDevShmKb` | {'int': 2914} |
| `tmpfsOtherKb` | {'int': 2914} |
| `tmpfsRunKb` | {'int': 2914} |
| `tmpfsRunUserKb` | {'int': 2914} |
| `tmpfsTailnetKb` | {'int': 2914} |
| `tmpfsTotalUsedKb` | {'int': 2914} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2914} |
| `boundedLogPssKb` | {'int': 2914} |
| `boxNodeOtherPssKb` | {'int': 2914} |
| `boxSystemPssKb` | {'int': 2914} |
| `cookiePersistPssKb` | {'int': 2914} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2914} |
| `desktopOtherPssKb` | {'int': 2914} |
| `egressTunnelPssKb` | {'int': 2914} |
| `execDaemonPrimaryPssKb` | {'int': 2914} |
| `execDaemonWindowProcesses` | {'int': 2914} |
| `execDaemonWindowPssKb` | {'int': 2914} |
| `exitWatchPssKb` | {'int': 2914} |
| `kind` | {'str': 2914} |
| `memoryTuning` | {'bool': 2914} |
| `memoryWatchPssKb` | {'int': 2914} |
| `picomPssKb` | {'int': 2914} |
| `playwrightServerPssKb` | {'int': 2914} |
| `playwrightWorkerPssKb` | {'int': 2914} |
| `sandHostPssKb` | {'int': 2914} |
| `sessionSyncPssKb` | {'int': 2914} |
| `storeFusePssKb` | {'int': 2914} |
| `supervisorPssKb` | {'int': 2914} |
| `systemdJournaldPssKb` | {'int': 2914} |
| `systemdOtherPssKb` | {'int': 2914} |
| `trustAnchorsPssKb` | {'int': 2914} |
| `uaGovernorPssKb` | {'int': 2914} |
| `unrecognizedNodeProcesses` | {'int': 2914} |
| `unrecognizedNodePssKb` | {'int': 2914} |
| `unrecognizedOtherPssKb` | {'int': 2914} |
| `webBotAuthPssKb` | {'int': 2914} |
| `websockifyPssKb` | {'int': 2914} |
| `windowRouterPssKb` | {'int': 2914} |
| `x11vncPssKb` | {'int': 2914} |
| `xfcePanelPssKb` | {'int': 2914} |
| `xfwm4PssKb` | {'int': 2914} |
| `xvfbPssKb` | {'int': 2914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2914 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
