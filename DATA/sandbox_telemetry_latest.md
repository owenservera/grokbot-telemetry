# sandbox_telemetry_parse — 2026-12-29 23:43:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2240254 lines=3183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1446 |
| `process_role_sample` | 1446 |
| `store_fuse_start` | 283 |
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
| `chromeBrowserPssKb` | {'int': 1446} |
| `chromeGpuPssKb` | {'int': 1446} |
| `chromeOtherPssKb` | {'int': 1446} |
| `chromeProcesses` | {'int': 1446} |
| `chromeProfiles` | {'int': 1446} |
| `chromeRendererMaxPssKb` | {'int': 1446} |
| `chromeRendererPssKb` | {'int': 1446} |
| `chromeRenderers` | {'int': 1446} |
| `chromeTabs` | {'int': 1446} |
| `chromeTabsProbedProfiles` | {'int': 1446} |
| `chromeUtilityPssKb` | {'int': 1446} |
| `desktopPssKb` | {'int': 1446} |
| `hostPssKb` | {'int': 1446} |
| `initMode` | {'str': 1446} |
| `kind` | {'str': 1446} |
| `memAvailableKb` | {'int': 1446} |
| `memTotalKb` | {'int': 1446} |
| `memoryTuning` | {'bool': 1446} |
| `otherPssKb` | {'int': 1446} |
| `processes` | {'int': 1446} |
| `pssFallbackProcesses` | {'int': 1446} |
| `pssShmemKb` | {'int': 1446} |
| `shmemKb` | {'int': 1446} |
| `systemdProcesses` | {'int': 1446} |
| `systemdPssKb` | {'int': 1446} |
| `tmpfsDevShmKb` | {'int': 1446} |
| `tmpfsOtherKb` | {'int': 1446} |
| `tmpfsRunKb` | {'int': 1446} |
| `tmpfsRunUserKb` | {'int': 1446} |
| `tmpfsTailnetKb` | {'int': 1446} |
| `tmpfsTotalUsedKb` | {'int': 1446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1446} |
| `boundedLogPssKb` | {'int': 1446} |
| `boxNodeOtherPssKb` | {'int': 1446} |
| `boxSystemPssKb` | {'int': 1446} |
| `cookiePersistPssKb` | {'int': 1446} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1446} |
| `desktopOtherPssKb` | {'int': 1446} |
| `egressTunnelPssKb` | {'int': 1446} |
| `execDaemonPrimaryPssKb` | {'int': 1446} |
| `execDaemonWindowProcesses` | {'int': 1446} |
| `execDaemonWindowPssKb` | {'int': 1446} |
| `exitWatchPssKb` | {'int': 1446} |
| `kind` | {'str': 1446} |
| `memoryTuning` | {'bool': 1446} |
| `memoryWatchPssKb` | {'int': 1446} |
| `picomPssKb` | {'int': 1446} |
| `playwrightServerPssKb` | {'int': 1446} |
| `playwrightWorkerPssKb` | {'int': 1446} |
| `sandHostPssKb` | {'int': 1446} |
| `sessionSyncPssKb` | {'int': 1446} |
| `storeFusePssKb` | {'int': 1446} |
| `supervisorPssKb` | {'int': 1446} |
| `systemdJournaldPssKb` | {'int': 1446} |
| `systemdOtherPssKb` | {'int': 1446} |
| `trustAnchorsPssKb` | {'int': 1446} |
| `uaGovernorPssKb` | {'int': 1446} |
| `unrecognizedNodeProcesses` | {'int': 1446} |
| `unrecognizedNodePssKb` | {'int': 1446} |
| `unrecognizedOtherPssKb` | {'int': 1446} |
| `webBotAuthPssKb` | {'int': 1446} |
| `websockifyPssKb` | {'int': 1446} |
| `windowRouterPssKb` | {'int': 1446} |
| `x11vncPssKb` | {'int': 1446} |
| `xfcePanelPssKb` | {'int': 1446} |
| `xfwm4PssKb` | {'int': 1446} |
| `xvfbPssKb` | {'int': 1446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 283} |
| `kind` | {'str': 283} |
| `source` | {'str': 283} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
