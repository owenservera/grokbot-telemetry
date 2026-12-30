# sandbox_telemetry_parse — 2026-12-30 11:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3014685 lines=4281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1946 |
| `process_role_sample` | 1946 |
| `store_fuse_start` | 381 |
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
| `chromeBrowserPssKb` | {'int': 1946} |
| `chromeGpuPssKb` | {'int': 1946} |
| `chromeOtherPssKb` | {'int': 1946} |
| `chromeProcesses` | {'int': 1946} |
| `chromeProfiles` | {'int': 1946} |
| `chromeRendererMaxPssKb` | {'int': 1946} |
| `chromeRendererPssKb` | {'int': 1946} |
| `chromeRenderers` | {'int': 1946} |
| `chromeTabs` | {'int': 1946} |
| `chromeTabsProbedProfiles` | {'int': 1946} |
| `chromeUtilityPssKb` | {'int': 1946} |
| `desktopPssKb` | {'int': 1946} |
| `hostPssKb` | {'int': 1946} |
| `initMode` | {'str': 1946} |
| `kind` | {'str': 1946} |
| `memAvailableKb` | {'int': 1946} |
| `memTotalKb` | {'int': 1946} |
| `memoryTuning` | {'bool': 1946} |
| `otherPssKb` | {'int': 1946} |
| `processes` | {'int': 1946} |
| `pssFallbackProcesses` | {'int': 1946} |
| `pssShmemKb` | {'int': 1946} |
| `shmemKb` | {'int': 1946} |
| `systemdProcesses` | {'int': 1946} |
| `systemdPssKb` | {'int': 1946} |
| `tmpfsDevShmKb` | {'int': 1946} |
| `tmpfsOtherKb` | {'int': 1946} |
| `tmpfsRunKb` | {'int': 1946} |
| `tmpfsRunUserKb` | {'int': 1946} |
| `tmpfsTailnetKb` | {'int': 1946} |
| `tmpfsTotalUsedKb` | {'int': 1946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1946} |
| `boundedLogPssKb` | {'int': 1946} |
| `boxNodeOtherPssKb` | {'int': 1946} |
| `boxSystemPssKb` | {'int': 1946} |
| `cookiePersistPssKb` | {'int': 1946} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1946} |
| `desktopOtherPssKb` | {'int': 1946} |
| `egressTunnelPssKb` | {'int': 1946} |
| `execDaemonPrimaryPssKb` | {'int': 1946} |
| `execDaemonWindowProcesses` | {'int': 1946} |
| `execDaemonWindowPssKb` | {'int': 1946} |
| `exitWatchPssKb` | {'int': 1946} |
| `kind` | {'str': 1946} |
| `memoryTuning` | {'bool': 1946} |
| `memoryWatchPssKb` | {'int': 1946} |
| `picomPssKb` | {'int': 1946} |
| `playwrightServerPssKb` | {'int': 1946} |
| `playwrightWorkerPssKb` | {'int': 1946} |
| `sandHostPssKb` | {'int': 1946} |
| `sessionSyncPssKb` | {'int': 1946} |
| `storeFusePssKb` | {'int': 1946} |
| `supervisorPssKb` | {'int': 1946} |
| `systemdJournaldPssKb` | {'int': 1946} |
| `systemdOtherPssKb` | {'int': 1946} |
| `trustAnchorsPssKb` | {'int': 1946} |
| `uaGovernorPssKb` | {'int': 1946} |
| `unrecognizedNodeProcesses` | {'int': 1946} |
| `unrecognizedNodePssKb` | {'int': 1946} |
| `unrecognizedOtherPssKb` | {'int': 1946} |
| `webBotAuthPssKb` | {'int': 1946} |
| `websockifyPssKb` | {'int': 1946} |
| `windowRouterPssKb` | {'int': 1946} |
| `x11vncPssKb` | {'int': 1946} |
| `xfcePanelPssKb` | {'int': 1946} |
| `xfwm4PssKb` | {'int': 1946} |
| `xvfbPssKb` | {'int': 1946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 381} |
| `kind` | {'str': 381} |
| `source` | {'str': 381} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
