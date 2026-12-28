# sandbox_telemetry_parse — 2026-12-28 19:31:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=347916 lines=505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 224 |
| `process_role_sample` | 224 |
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
| `chromeBrowserPssKb` | {'int': 224} |
| `chromeGpuPssKb` | {'int': 224} |
| `chromeOtherPssKb` | {'int': 224} |
| `chromeProcesses` | {'int': 224} |
| `chromeProfiles` | {'int': 224} |
| `chromeRendererMaxPssKb` | {'int': 224} |
| `chromeRendererPssKb` | {'int': 224} |
| `chromeRenderers` | {'int': 224} |
| `chromeTabs` | {'int': 224} |
| `chromeTabsProbedProfiles` | {'int': 224} |
| `chromeUtilityPssKb` | {'int': 224} |
| `desktopPssKb` | {'int': 224} |
| `hostPssKb` | {'int': 224} |
| `initMode` | {'str': 224} |
| `kind` | {'str': 224} |
| `memAvailableKb` | {'int': 224} |
| `memTotalKb` | {'int': 224} |
| `memoryTuning` | {'bool': 224} |
| `otherPssKb` | {'int': 224} |
| `processes` | {'int': 224} |
| `pssFallbackProcesses` | {'int': 224} |
| `pssShmemKb` | {'int': 224} |
| `shmemKb` | {'int': 224} |
| `systemdProcesses` | {'int': 224} |
| `systemdPssKb` | {'int': 224} |
| `tmpfsDevShmKb` | {'int': 224} |
| `tmpfsOtherKb` | {'int': 224} |
| `tmpfsRunKb` | {'int': 224} |
| `tmpfsRunUserKb` | {'int': 224} |
| `tmpfsTailnetKb` | {'int': 224} |
| `tmpfsTotalUsedKb` | {'int': 224} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 224} |
| `boundedLogPssKb` | {'int': 224} |
| `boxNodeOtherPssKb` | {'int': 224} |
| `boxSystemPssKb` | {'int': 224} |
| `cookiePersistPssKb` | {'int': 224} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 224} |
| `desktopOtherPssKb` | {'int': 224} |
| `egressTunnelPssKb` | {'int': 224} |
| `execDaemonPrimaryPssKb` | {'int': 224} |
| `execDaemonWindowProcesses` | {'int': 224} |
| `execDaemonWindowPssKb` | {'int': 224} |
| `exitWatchPssKb` | {'int': 224} |
| `kind` | {'str': 224} |
| `memoryTuning` | {'bool': 224} |
| `memoryWatchPssKb` | {'int': 224} |
| `picomPssKb` | {'int': 224} |
| `playwrightServerPssKb` | {'int': 224} |
| `playwrightWorkerPssKb` | {'int': 224} |
| `sandHostPssKb` | {'int': 224} |
| `sessionSyncPssKb` | {'int': 224} |
| `storeFusePssKb` | {'int': 224} |
| `supervisorPssKb` | {'int': 224} |
| `systemdJournaldPssKb` | {'int': 224} |
| `systemdOtherPssKb` | {'int': 224} |
| `trustAnchorsPssKb` | {'int': 224} |
| `uaGovernorPssKb` | {'int': 224} |
| `unrecognizedNodeProcesses` | {'int': 224} |
| `unrecognizedNodePssKb` | {'int': 224} |
| `unrecognizedOtherPssKb` | {'int': 224} |
| `webBotAuthPssKb` | {'int': 224} |
| `websockifyPssKb` | {'int': 224} |
| `windowRouterPssKb` | {'int': 224} |
| `x11vncPssKb` | {'int': 224} |
| `xfcePanelPssKb` | {'int': 224} |
| `xfwm4PssKb` | {'int': 224} |
| `xvfbPssKb` | {'int': 224} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 49} |
| `kind` | {'str': 49} |
| `source` | {'str': 49} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=224 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
