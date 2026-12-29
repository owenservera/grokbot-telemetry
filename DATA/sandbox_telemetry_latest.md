# sandbox_telemetry_parse — 2026-12-29 17:43:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1828622 lines=2605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1180 |
| `process_role_sample` | 1180 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1180} |
| `chromeGpuPssKb` | {'int': 1180} |
| `chromeOtherPssKb` | {'int': 1180} |
| `chromeProcesses` | {'int': 1180} |
| `chromeProfiles` | {'int': 1180} |
| `chromeRendererMaxPssKb` | {'int': 1180} |
| `chromeRendererPssKb` | {'int': 1180} |
| `chromeRenderers` | {'int': 1180} |
| `chromeTabs` | {'int': 1180} |
| `chromeTabsProbedProfiles` | {'int': 1180} |
| `chromeUtilityPssKb` | {'int': 1180} |
| `desktopPssKb` | {'int': 1180} |
| `hostPssKb` | {'int': 1180} |
| `initMode` | {'str': 1180} |
| `kind` | {'str': 1180} |
| `memAvailableKb` | {'int': 1180} |
| `memTotalKb` | {'int': 1180} |
| `memoryTuning` | {'bool': 1180} |
| `otherPssKb` | {'int': 1180} |
| `processes` | {'int': 1180} |
| `pssFallbackProcesses` | {'int': 1180} |
| `pssShmemKb` | {'int': 1180} |
| `shmemKb` | {'int': 1180} |
| `systemdProcesses` | {'int': 1180} |
| `systemdPssKb` | {'int': 1180} |
| `tmpfsDevShmKb` | {'int': 1180} |
| `tmpfsOtherKb` | {'int': 1180} |
| `tmpfsRunKb` | {'int': 1180} |
| `tmpfsRunUserKb` | {'int': 1180} |
| `tmpfsTailnetKb` | {'int': 1180} |
| `tmpfsTotalUsedKb` | {'int': 1180} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1180} |
| `boundedLogPssKb` | {'int': 1180} |
| `boxNodeOtherPssKb` | {'int': 1180} |
| `boxSystemPssKb` | {'int': 1180} |
| `cookiePersistPssKb` | {'int': 1180} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1180} |
| `desktopOtherPssKb` | {'int': 1180} |
| `egressTunnelPssKb` | {'int': 1180} |
| `execDaemonPrimaryPssKb` | {'int': 1180} |
| `execDaemonWindowProcesses` | {'int': 1180} |
| `execDaemonWindowPssKb` | {'int': 1180} |
| `exitWatchPssKb` | {'int': 1180} |
| `kind` | {'str': 1180} |
| `memoryTuning` | {'bool': 1180} |
| `memoryWatchPssKb` | {'int': 1180} |
| `picomPssKb` | {'int': 1180} |
| `playwrightServerPssKb` | {'int': 1180} |
| `playwrightWorkerPssKb` | {'int': 1180} |
| `sandHostPssKb` | {'int': 1180} |
| `sessionSyncPssKb` | {'int': 1180} |
| `storeFusePssKb` | {'int': 1180} |
| `supervisorPssKb` | {'int': 1180} |
| `systemdJournaldPssKb` | {'int': 1180} |
| `systemdOtherPssKb` | {'int': 1180} |
| `trustAnchorsPssKb` | {'int': 1180} |
| `uaGovernorPssKb` | {'int': 1180} |
| `unrecognizedNodeProcesses` | {'int': 1180} |
| `unrecognizedNodePssKb` | {'int': 1180} |
| `unrecognizedOtherPssKb` | {'int': 1180} |
| `webBotAuthPssKb` | {'int': 1180} |
| `websockifyPssKb` | {'int': 1180} |
| `windowRouterPssKb` | {'int': 1180} |
| `x11vncPssKb` | {'int': 1180} |
| `xfcePanelPssKb` | {'int': 1180} |
| `xfwm4PssKb` | {'int': 1180} |
| `xvfbPssKb` | {'int': 1180} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1180 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
