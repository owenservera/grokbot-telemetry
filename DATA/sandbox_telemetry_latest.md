# sandbox_telemetry_parse — 2026-12-29 04:08:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=930795 lines=1334
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 600 |
| `process_role_sample` | 600 |
| `store_fuse_start` | 126 |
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
| `chromeBrowserPssKb` | {'int': 600} |
| `chromeGpuPssKb` | {'int': 600} |
| `chromeOtherPssKb` | {'int': 600} |
| `chromeProcesses` | {'int': 600} |
| `chromeProfiles` | {'int': 600} |
| `chromeRendererMaxPssKb` | {'int': 600} |
| `chromeRendererPssKb` | {'int': 600} |
| `chromeRenderers` | {'int': 600} |
| `chromeTabs` | {'int': 600} |
| `chromeTabsProbedProfiles` | {'int': 600} |
| `chromeUtilityPssKb` | {'int': 600} |
| `desktopPssKb` | {'int': 600} |
| `hostPssKb` | {'int': 600} |
| `initMode` | {'str': 600} |
| `kind` | {'str': 600} |
| `memAvailableKb` | {'int': 600} |
| `memTotalKb` | {'int': 600} |
| `memoryTuning` | {'bool': 600} |
| `otherPssKb` | {'int': 600} |
| `processes` | {'int': 600} |
| `pssFallbackProcesses` | {'int': 600} |
| `pssShmemKb` | {'int': 600} |
| `shmemKb` | {'int': 600} |
| `systemdProcesses` | {'int': 600} |
| `systemdPssKb` | {'int': 600} |
| `tmpfsDevShmKb` | {'int': 600} |
| `tmpfsOtherKb` | {'int': 600} |
| `tmpfsRunKb` | {'int': 600} |
| `tmpfsRunUserKb` | {'int': 600} |
| `tmpfsTailnetKb` | {'int': 600} |
| `tmpfsTotalUsedKb` | {'int': 600} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 600} |
| `boundedLogPssKb` | {'int': 600} |
| `boxNodeOtherPssKb` | {'int': 600} |
| `boxSystemPssKb` | {'int': 600} |
| `cookiePersistPssKb` | {'int': 600} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 600} |
| `desktopOtherPssKb` | {'int': 600} |
| `egressTunnelPssKb` | {'int': 600} |
| `execDaemonPrimaryPssKb` | {'int': 600} |
| `execDaemonWindowProcesses` | {'int': 600} |
| `execDaemonWindowPssKb` | {'int': 600} |
| `exitWatchPssKb` | {'int': 600} |
| `kind` | {'str': 600} |
| `memoryTuning` | {'bool': 600} |
| `memoryWatchPssKb` | {'int': 600} |
| `picomPssKb` | {'int': 600} |
| `playwrightServerPssKb` | {'int': 600} |
| `playwrightWorkerPssKb` | {'int': 600} |
| `sandHostPssKb` | {'int': 600} |
| `sessionSyncPssKb` | {'int': 600} |
| `storeFusePssKb` | {'int': 600} |
| `supervisorPssKb` | {'int': 600} |
| `systemdJournaldPssKb` | {'int': 600} |
| `systemdOtherPssKb` | {'int': 600} |
| `trustAnchorsPssKb` | {'int': 600} |
| `uaGovernorPssKb` | {'int': 600} |
| `unrecognizedNodeProcesses` | {'int': 600} |
| `unrecognizedNodePssKb` | {'int': 600} |
| `unrecognizedOtherPssKb` | {'int': 600} |
| `webBotAuthPssKb` | {'int': 600} |
| `websockifyPssKb` | {'int': 600} |
| `windowRouterPssKb` | {'int': 600} |
| `x11vncPssKb` | {'int': 600} |
| `xfcePanelPssKb` | {'int': 600} |
| `xfwm4PssKb` | {'int': 600} |
| `xvfbPssKb` | {'int': 600} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 126} |
| `kind` | {'str': 126} |
| `source` | {'str': 126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=600 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
