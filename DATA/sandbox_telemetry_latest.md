# sandbox_telemetry_parse — 2026-12-28 19:29:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=346380 lines=503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 223 |
| `process_role_sample` | 223 |
| `store_fuse_start` | 49 |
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
| `chromeBrowserPssKb` | {'int': 223} |
| `chromeGpuPssKb` | {'int': 223} |
| `chromeOtherPssKb` | {'int': 223} |
| `chromeProcesses` | {'int': 223} |
| `chromeProfiles` | {'int': 223} |
| `chromeRendererMaxPssKb` | {'int': 223} |
| `chromeRendererPssKb` | {'int': 223} |
| `chromeRenderers` | {'int': 223} |
| `chromeTabs` | {'int': 223} |
| `chromeTabsProbedProfiles` | {'int': 223} |
| `chromeUtilityPssKb` | {'int': 223} |
| `desktopPssKb` | {'int': 223} |
| `hostPssKb` | {'int': 223} |
| `initMode` | {'str': 223} |
| `kind` | {'str': 223} |
| `memAvailableKb` | {'int': 223} |
| `memTotalKb` | {'int': 223} |
| `memoryTuning` | {'bool': 223} |
| `otherPssKb` | {'int': 223} |
| `processes` | {'int': 223} |
| `pssFallbackProcesses` | {'int': 223} |
| `pssShmemKb` | {'int': 223} |
| `shmemKb` | {'int': 223} |
| `systemdProcesses` | {'int': 223} |
| `systemdPssKb` | {'int': 223} |
| `tmpfsDevShmKb` | {'int': 223} |
| `tmpfsOtherKb` | {'int': 223} |
| `tmpfsRunKb` | {'int': 223} |
| `tmpfsRunUserKb` | {'int': 223} |
| `tmpfsTailnetKb` | {'int': 223} |
| `tmpfsTotalUsedKb` | {'int': 223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 223} |
| `boundedLogPssKb` | {'int': 223} |
| `boxNodeOtherPssKb` | {'int': 223} |
| `boxSystemPssKb` | {'int': 223} |
| `cookiePersistPssKb` | {'int': 223} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 223} |
| `desktopOtherPssKb` | {'int': 223} |
| `egressTunnelPssKb` | {'int': 223} |
| `execDaemonPrimaryPssKb` | {'int': 223} |
| `execDaemonWindowProcesses` | {'int': 223} |
| `execDaemonWindowPssKb` | {'int': 223} |
| `exitWatchPssKb` | {'int': 223} |
| `kind` | {'str': 223} |
| `memoryTuning` | {'bool': 223} |
| `memoryWatchPssKb` | {'int': 223} |
| `picomPssKb` | {'int': 223} |
| `playwrightServerPssKb` | {'int': 223} |
| `playwrightWorkerPssKb` | {'int': 223} |
| `sandHostPssKb` | {'int': 223} |
| `sessionSyncPssKb` | {'int': 223} |
| `storeFusePssKb` | {'int': 223} |
| `supervisorPssKb` | {'int': 223} |
| `systemdJournaldPssKb` | {'int': 223} |
| `systemdOtherPssKb` | {'int': 223} |
| `trustAnchorsPssKb` | {'int': 223} |
| `uaGovernorPssKb` | {'int': 223} |
| `unrecognizedNodeProcesses` | {'int': 223} |
| `unrecognizedNodePssKb` | {'int': 223} |
| `unrecognizedOtherPssKb` | {'int': 223} |
| `webBotAuthPssKb` | {'int': 223} |
| `websockifyPssKb` | {'int': 223} |
| `windowRouterPssKb` | {'int': 223} |
| `x11vncPssKb` | {'int': 223} |
| `xfcePanelPssKb` | {'int': 223} |
| `xfwm4PssKb` | {'int': 223} |
| `xvfbPssKb` | {'int': 223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 49} |
| `kind` | {'str': 49} |
| `source` | {'str': 49} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
