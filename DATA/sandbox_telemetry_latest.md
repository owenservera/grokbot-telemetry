# sandbox_telemetry_parse — 2026-12-29 19:57:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1992435 lines=2832
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1286 |
| `process_role_sample` | 1286 |
| `store_fuse_start` | 252 |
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
| `chromeBrowserPssKb` | {'int': 1286} |
| `chromeGpuPssKb` | {'int': 1286} |
| `chromeOtherPssKb` | {'int': 1286} |
| `chromeProcesses` | {'int': 1286} |
| `chromeProfiles` | {'int': 1286} |
| `chromeRendererMaxPssKb` | {'int': 1286} |
| `chromeRendererPssKb` | {'int': 1286} |
| `chromeRenderers` | {'int': 1286} |
| `chromeTabs` | {'int': 1286} |
| `chromeTabsProbedProfiles` | {'int': 1286} |
| `chromeUtilityPssKb` | {'int': 1286} |
| `desktopPssKb` | {'int': 1286} |
| `hostPssKb` | {'int': 1286} |
| `initMode` | {'str': 1286} |
| `kind` | {'str': 1286} |
| `memAvailableKb` | {'int': 1286} |
| `memTotalKb` | {'int': 1286} |
| `memoryTuning` | {'bool': 1286} |
| `otherPssKb` | {'int': 1286} |
| `processes` | {'int': 1286} |
| `pssFallbackProcesses` | {'int': 1286} |
| `pssShmemKb` | {'int': 1286} |
| `shmemKb` | {'int': 1286} |
| `systemdProcesses` | {'int': 1286} |
| `systemdPssKb` | {'int': 1286} |
| `tmpfsDevShmKb` | {'int': 1286} |
| `tmpfsOtherKb` | {'int': 1286} |
| `tmpfsRunKb` | {'int': 1286} |
| `tmpfsRunUserKb` | {'int': 1286} |
| `tmpfsTailnetKb` | {'int': 1286} |
| `tmpfsTotalUsedKb` | {'int': 1286} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1286} |
| `boundedLogPssKb` | {'int': 1286} |
| `boxNodeOtherPssKb` | {'int': 1286} |
| `boxSystemPssKb` | {'int': 1286} |
| `cookiePersistPssKb` | {'int': 1286} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1286} |
| `desktopOtherPssKb` | {'int': 1286} |
| `egressTunnelPssKb` | {'int': 1286} |
| `execDaemonPrimaryPssKb` | {'int': 1286} |
| `execDaemonWindowProcesses` | {'int': 1286} |
| `execDaemonWindowPssKb` | {'int': 1286} |
| `exitWatchPssKb` | {'int': 1286} |
| `kind` | {'str': 1286} |
| `memoryTuning` | {'bool': 1286} |
| `memoryWatchPssKb` | {'int': 1286} |
| `picomPssKb` | {'int': 1286} |
| `playwrightServerPssKb` | {'int': 1286} |
| `playwrightWorkerPssKb` | {'int': 1286} |
| `sandHostPssKb` | {'int': 1286} |
| `sessionSyncPssKb` | {'int': 1286} |
| `storeFusePssKb` | {'int': 1286} |
| `supervisorPssKb` | {'int': 1286} |
| `systemdJournaldPssKb` | {'int': 1286} |
| `systemdOtherPssKb` | {'int': 1286} |
| `trustAnchorsPssKb` | {'int': 1286} |
| `uaGovernorPssKb` | {'int': 1286} |
| `unrecognizedNodeProcesses` | {'int': 1286} |
| `unrecognizedNodePssKb` | {'int': 1286} |
| `unrecognizedOtherPssKb` | {'int': 1286} |
| `webBotAuthPssKb` | {'int': 1286} |
| `websockifyPssKb` | {'int': 1286} |
| `windowRouterPssKb` | {'int': 1286} |
| `x11vncPssKb` | {'int': 1286} |
| `xfcePanelPssKb` | {'int': 1286} |
| `xfwm4PssKb` | {'int': 1286} |
| `xvfbPssKb` | {'int': 1286} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 252} |
| `kind` | {'str': 252} |
| `source` | {'str': 252} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1286 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
