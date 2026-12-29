# sandbox_telemetry_parse — 2026-12-29 22:25:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2153587 lines=3061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1390 |
| `process_role_sample` | 1390 |
| `store_fuse_start` | 273 |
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
| `chromeBrowserPssKb` | {'int': 1390} |
| `chromeGpuPssKb` | {'int': 1390} |
| `chromeOtherPssKb` | {'int': 1390} |
| `chromeProcesses` | {'int': 1390} |
| `chromeProfiles` | {'int': 1390} |
| `chromeRendererMaxPssKb` | {'int': 1390} |
| `chromeRendererPssKb` | {'int': 1390} |
| `chromeRenderers` | {'int': 1390} |
| `chromeTabs` | {'int': 1390} |
| `chromeTabsProbedProfiles` | {'int': 1390} |
| `chromeUtilityPssKb` | {'int': 1390} |
| `desktopPssKb` | {'int': 1390} |
| `hostPssKb` | {'int': 1390} |
| `initMode` | {'str': 1390} |
| `kind` | {'str': 1390} |
| `memAvailableKb` | {'int': 1390} |
| `memTotalKb` | {'int': 1390} |
| `memoryTuning` | {'bool': 1390} |
| `otherPssKb` | {'int': 1390} |
| `processes` | {'int': 1390} |
| `pssFallbackProcesses` | {'int': 1390} |
| `pssShmemKb` | {'int': 1390} |
| `shmemKb` | {'int': 1390} |
| `systemdProcesses` | {'int': 1390} |
| `systemdPssKb` | {'int': 1390} |
| `tmpfsDevShmKb` | {'int': 1390} |
| `tmpfsOtherKb` | {'int': 1390} |
| `tmpfsRunKb` | {'int': 1390} |
| `tmpfsRunUserKb` | {'int': 1390} |
| `tmpfsTailnetKb` | {'int': 1390} |
| `tmpfsTotalUsedKb` | {'int': 1390} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1390} |
| `boundedLogPssKb` | {'int': 1390} |
| `boxNodeOtherPssKb` | {'int': 1390} |
| `boxSystemPssKb` | {'int': 1390} |
| `cookiePersistPssKb` | {'int': 1390} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1390} |
| `desktopOtherPssKb` | {'int': 1390} |
| `egressTunnelPssKb` | {'int': 1390} |
| `execDaemonPrimaryPssKb` | {'int': 1390} |
| `execDaemonWindowProcesses` | {'int': 1390} |
| `execDaemonWindowPssKb` | {'int': 1390} |
| `exitWatchPssKb` | {'int': 1390} |
| `kind` | {'str': 1390} |
| `memoryTuning` | {'bool': 1390} |
| `memoryWatchPssKb` | {'int': 1390} |
| `picomPssKb` | {'int': 1390} |
| `playwrightServerPssKb` | {'int': 1390} |
| `playwrightWorkerPssKb` | {'int': 1390} |
| `sandHostPssKb` | {'int': 1390} |
| `sessionSyncPssKb` | {'int': 1390} |
| `storeFusePssKb` | {'int': 1390} |
| `supervisorPssKb` | {'int': 1390} |
| `systemdJournaldPssKb` | {'int': 1390} |
| `systemdOtherPssKb` | {'int': 1390} |
| `trustAnchorsPssKb` | {'int': 1390} |
| `uaGovernorPssKb` | {'int': 1390} |
| `unrecognizedNodeProcesses` | {'int': 1390} |
| `unrecognizedNodePssKb` | {'int': 1390} |
| `unrecognizedOtherPssKb` | {'int': 1390} |
| `webBotAuthPssKb` | {'int': 1390} |
| `websockifyPssKb` | {'int': 1390} |
| `windowRouterPssKb` | {'int': 1390} |
| `x11vncPssKb` | {'int': 1390} |
| `xfcePanelPssKb` | {'int': 1390} |
| `xfwm4PssKb` | {'int': 1390} |
| `xvfbPssKb` | {'int': 1390} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 273} |
| `kind` | {'str': 273} |
| `source` | {'str': 273} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1390 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
