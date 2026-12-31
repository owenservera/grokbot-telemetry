# sandbox_telemetry_parse — 2026-12-31 04:07:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4101893 lines=5839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2647 |
| `process_role_sample` | 2647 |
| `store_fuse_start` | 533 |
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
| `chromeBrowserPssKb` | {'int': 2647} |
| `chromeGpuPssKb` | {'int': 2647} |
| `chromeOtherPssKb` | {'int': 2647} |
| `chromeProcesses` | {'int': 2647} |
| `chromeProfiles` | {'int': 2647} |
| `chromeRendererMaxPssKb` | {'int': 2647} |
| `chromeRendererPssKb` | {'int': 2647} |
| `chromeRenderers` | {'int': 2647} |
| `chromeTabs` | {'int': 2647} |
| `chromeTabsProbedProfiles` | {'int': 2647} |
| `chromeUtilityPssKb` | {'int': 2647} |
| `desktopPssKb` | {'int': 2647} |
| `hostPssKb` | {'int': 2647} |
| `initMode` | {'str': 2647} |
| `kind` | {'str': 2647} |
| `memAvailableKb` | {'int': 2647} |
| `memTotalKb` | {'int': 2647} |
| `memoryTuning` | {'bool': 2647} |
| `otherPssKb` | {'int': 2647} |
| `processes` | {'int': 2647} |
| `pssFallbackProcesses` | {'int': 2647} |
| `pssShmemKb` | {'int': 2647} |
| `shmemKb` | {'int': 2647} |
| `systemdProcesses` | {'int': 2647} |
| `systemdPssKb` | {'int': 2647} |
| `tmpfsDevShmKb` | {'int': 2647} |
| `tmpfsOtherKb` | {'int': 2647} |
| `tmpfsRunKb` | {'int': 2647} |
| `tmpfsRunUserKb` | {'int': 2647} |
| `tmpfsTailnetKb` | {'int': 2647} |
| `tmpfsTotalUsedKb` | {'int': 2647} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2647} |
| `boundedLogPssKb` | {'int': 2647} |
| `boxNodeOtherPssKb` | {'int': 2647} |
| `boxSystemPssKb` | {'int': 2647} |
| `cookiePersistPssKb` | {'int': 2647} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2647} |
| `desktopOtherPssKb` | {'int': 2647} |
| `egressTunnelPssKb` | {'int': 2647} |
| `execDaemonPrimaryPssKb` | {'int': 2647} |
| `execDaemonWindowProcesses` | {'int': 2647} |
| `execDaemonWindowPssKb` | {'int': 2647} |
| `exitWatchPssKb` | {'int': 2647} |
| `kind` | {'str': 2647} |
| `memoryTuning` | {'bool': 2647} |
| `memoryWatchPssKb` | {'int': 2647} |
| `picomPssKb` | {'int': 2647} |
| `playwrightServerPssKb` | {'int': 2647} |
| `playwrightWorkerPssKb` | {'int': 2647} |
| `sandHostPssKb` | {'int': 2647} |
| `sessionSyncPssKb` | {'int': 2647} |
| `storeFusePssKb` | {'int': 2647} |
| `supervisorPssKb` | {'int': 2647} |
| `systemdJournaldPssKb` | {'int': 2647} |
| `systemdOtherPssKb` | {'int': 2647} |
| `trustAnchorsPssKb` | {'int': 2647} |
| `uaGovernorPssKb` | {'int': 2647} |
| `unrecognizedNodeProcesses` | {'int': 2647} |
| `unrecognizedNodePssKb` | {'int': 2647} |
| `unrecognizedOtherPssKb` | {'int': 2647} |
| `webBotAuthPssKb` | {'int': 2647} |
| `websockifyPssKb` | {'int': 2647} |
| `windowRouterPssKb` | {'int': 2647} |
| `x11vncPssKb` | {'int': 2647} |
| `xfcePanelPssKb` | {'int': 2647} |
| `xfwm4PssKb` | {'int': 2647} |
| `xvfbPssKb` | {'int': 2647} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 533} |
| `kind` | {'str': 533} |
| `source` | {'str': 533} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2647 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
