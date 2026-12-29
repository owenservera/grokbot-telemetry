# sandbox_telemetry_parse — 2026-12-29 19:43:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1972403 lines=2805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1273 |
| `process_role_sample` | 1273 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1273} |
| `chromeGpuPssKb` | {'int': 1273} |
| `chromeOtherPssKb` | {'int': 1273} |
| `chromeProcesses` | {'int': 1273} |
| `chromeProfiles` | {'int': 1273} |
| `chromeRendererMaxPssKb` | {'int': 1273} |
| `chromeRendererPssKb` | {'int': 1273} |
| `chromeRenderers` | {'int': 1273} |
| `chromeTabs` | {'int': 1273} |
| `chromeTabsProbedProfiles` | {'int': 1273} |
| `chromeUtilityPssKb` | {'int': 1273} |
| `desktopPssKb` | {'int': 1273} |
| `hostPssKb` | {'int': 1273} |
| `initMode` | {'str': 1273} |
| `kind` | {'str': 1273} |
| `memAvailableKb` | {'int': 1273} |
| `memTotalKb` | {'int': 1273} |
| `memoryTuning` | {'bool': 1273} |
| `otherPssKb` | {'int': 1273} |
| `processes` | {'int': 1273} |
| `pssFallbackProcesses` | {'int': 1273} |
| `pssShmemKb` | {'int': 1273} |
| `shmemKb` | {'int': 1273} |
| `systemdProcesses` | {'int': 1273} |
| `systemdPssKb` | {'int': 1273} |
| `tmpfsDevShmKb` | {'int': 1273} |
| `tmpfsOtherKb` | {'int': 1273} |
| `tmpfsRunKb` | {'int': 1273} |
| `tmpfsRunUserKb` | {'int': 1273} |
| `tmpfsTailnetKb` | {'int': 1273} |
| `tmpfsTotalUsedKb` | {'int': 1273} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1273} |
| `boundedLogPssKb` | {'int': 1273} |
| `boxNodeOtherPssKb` | {'int': 1273} |
| `boxSystemPssKb` | {'int': 1273} |
| `cookiePersistPssKb` | {'int': 1273} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1273} |
| `desktopOtherPssKb` | {'int': 1273} |
| `egressTunnelPssKb` | {'int': 1273} |
| `execDaemonPrimaryPssKb` | {'int': 1273} |
| `execDaemonWindowProcesses` | {'int': 1273} |
| `execDaemonWindowPssKb` | {'int': 1273} |
| `exitWatchPssKb` | {'int': 1273} |
| `kind` | {'str': 1273} |
| `memoryTuning` | {'bool': 1273} |
| `memoryWatchPssKb` | {'int': 1273} |
| `picomPssKb` | {'int': 1273} |
| `playwrightServerPssKb` | {'int': 1273} |
| `playwrightWorkerPssKb` | {'int': 1273} |
| `sandHostPssKb` | {'int': 1273} |
| `sessionSyncPssKb` | {'int': 1273} |
| `storeFusePssKb` | {'int': 1273} |
| `supervisorPssKb` | {'int': 1273} |
| `systemdJournaldPssKb` | {'int': 1273} |
| `systemdOtherPssKb` | {'int': 1273} |
| `trustAnchorsPssKb` | {'int': 1273} |
| `uaGovernorPssKb` | {'int': 1273} |
| `unrecognizedNodeProcesses` | {'int': 1273} |
| `unrecognizedNodePssKb` | {'int': 1273} |
| `unrecognizedOtherPssKb` | {'int': 1273} |
| `webBotAuthPssKb` | {'int': 1273} |
| `websockifyPssKb` | {'int': 1273} |
| `windowRouterPssKb` | {'int': 1273} |
| `x11vncPssKb` | {'int': 1273} |
| `xfcePanelPssKb` | {'int': 1273} |
| `xfwm4PssKb` | {'int': 1273} |
| `xvfbPssKb` | {'int': 1273} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1273 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
