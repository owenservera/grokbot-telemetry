# sandbox_telemetry_parse — 2026-12-29 20:19:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2012749 lines=2863
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1299 |
| `process_role_sample` | 1299 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1299} |
| `chromeGpuPssKb` | {'int': 1299} |
| `chromeOtherPssKb` | {'int': 1299} |
| `chromeProcesses` | {'int': 1299} |
| `chromeProfiles` | {'int': 1299} |
| `chromeRendererMaxPssKb` | {'int': 1299} |
| `chromeRendererPssKb` | {'int': 1299} |
| `chromeRenderers` | {'int': 1299} |
| `chromeTabs` | {'int': 1299} |
| `chromeTabsProbedProfiles` | {'int': 1299} |
| `chromeUtilityPssKb` | {'int': 1299} |
| `desktopPssKb` | {'int': 1299} |
| `hostPssKb` | {'int': 1299} |
| `initMode` | {'str': 1299} |
| `kind` | {'str': 1299} |
| `memAvailableKb` | {'int': 1299} |
| `memTotalKb` | {'int': 1299} |
| `memoryTuning` | {'bool': 1299} |
| `otherPssKb` | {'int': 1299} |
| `processes` | {'int': 1299} |
| `pssFallbackProcesses` | {'int': 1299} |
| `pssShmemKb` | {'int': 1299} |
| `shmemKb` | {'int': 1299} |
| `systemdProcesses` | {'int': 1299} |
| `systemdPssKb` | {'int': 1299} |
| `tmpfsDevShmKb` | {'int': 1299} |
| `tmpfsOtherKb` | {'int': 1299} |
| `tmpfsRunKb` | {'int': 1299} |
| `tmpfsRunUserKb` | {'int': 1299} |
| `tmpfsTailnetKb` | {'int': 1299} |
| `tmpfsTotalUsedKb` | {'int': 1299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1299} |
| `boundedLogPssKb` | {'int': 1299} |
| `boxNodeOtherPssKb` | {'int': 1299} |
| `boxSystemPssKb` | {'int': 1299} |
| `cookiePersistPssKb` | {'int': 1299} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1299} |
| `desktopOtherPssKb` | {'int': 1299} |
| `egressTunnelPssKb` | {'int': 1299} |
| `execDaemonPrimaryPssKb` | {'int': 1299} |
| `execDaemonWindowProcesses` | {'int': 1299} |
| `execDaemonWindowPssKb` | {'int': 1299} |
| `exitWatchPssKb` | {'int': 1299} |
| `kind` | {'str': 1299} |
| `memoryTuning` | {'bool': 1299} |
| `memoryWatchPssKb` | {'int': 1299} |
| `picomPssKb` | {'int': 1299} |
| `playwrightServerPssKb` | {'int': 1299} |
| `playwrightWorkerPssKb` | {'int': 1299} |
| `sandHostPssKb` | {'int': 1299} |
| `sessionSyncPssKb` | {'int': 1299} |
| `storeFusePssKb` | {'int': 1299} |
| `supervisorPssKb` | {'int': 1299} |
| `systemdJournaldPssKb` | {'int': 1299} |
| `systemdOtherPssKb` | {'int': 1299} |
| `trustAnchorsPssKb` | {'int': 1299} |
| `uaGovernorPssKb` | {'int': 1299} |
| `unrecognizedNodeProcesses` | {'int': 1299} |
| `unrecognizedNodePssKb` | {'int': 1299} |
| `unrecognizedOtherPssKb` | {'int': 1299} |
| `webBotAuthPssKb` | {'int': 1299} |
| `websockifyPssKb` | {'int': 1299} |
| `windowRouterPssKb` | {'int': 1299} |
| `x11vncPssKb` | {'int': 1299} |
| `xfcePanelPssKb` | {'int': 1299} |
| `xfwm4PssKb` | {'int': 1299} |
| `xvfbPssKb` | {'int': 1299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
