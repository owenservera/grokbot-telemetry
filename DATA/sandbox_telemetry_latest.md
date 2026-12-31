# sandbox_telemetry_parse — 2026-12-31 11:50:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4614511 lines=6564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2978 |
| `process_role_sample` | 2978 |
| `store_fuse_start` | 596 |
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
| `chromeBrowserPssKb` | {'int': 2978} |
| `chromeGpuPssKb` | {'int': 2978} |
| `chromeOtherPssKb` | {'int': 2978} |
| `chromeProcesses` | {'int': 2978} |
| `chromeProfiles` | {'int': 2978} |
| `chromeRendererMaxPssKb` | {'int': 2978} |
| `chromeRendererPssKb` | {'int': 2978} |
| `chromeRenderers` | {'int': 2978} |
| `chromeTabs` | {'int': 2978} |
| `chromeTabsProbedProfiles` | {'int': 2978} |
| `chromeUtilityPssKb` | {'int': 2978} |
| `desktopPssKb` | {'int': 2978} |
| `hostPssKb` | {'int': 2978} |
| `initMode` | {'str': 2978} |
| `kind` | {'str': 2978} |
| `memAvailableKb` | {'int': 2978} |
| `memTotalKb` | {'int': 2978} |
| `memoryTuning` | {'bool': 2978} |
| `otherPssKb` | {'int': 2978} |
| `processes` | {'int': 2978} |
| `pssFallbackProcesses` | {'int': 2978} |
| `pssShmemKb` | {'int': 2978} |
| `shmemKb` | {'int': 2978} |
| `systemdProcesses` | {'int': 2978} |
| `systemdPssKb` | {'int': 2978} |
| `tmpfsDevShmKb` | {'int': 2978} |
| `tmpfsOtherKb` | {'int': 2978} |
| `tmpfsRunKb` | {'int': 2978} |
| `tmpfsRunUserKb` | {'int': 2978} |
| `tmpfsTailnetKb` | {'int': 2978} |
| `tmpfsTotalUsedKb` | {'int': 2978} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2978} |
| `boundedLogPssKb` | {'int': 2978} |
| `boxNodeOtherPssKb` | {'int': 2978} |
| `boxSystemPssKb` | {'int': 2978} |
| `cookiePersistPssKb` | {'int': 2978} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2978} |
| `desktopOtherPssKb` | {'int': 2978} |
| `egressTunnelPssKb` | {'int': 2978} |
| `execDaemonPrimaryPssKb` | {'int': 2978} |
| `execDaemonWindowProcesses` | {'int': 2978} |
| `execDaemonWindowPssKb` | {'int': 2978} |
| `exitWatchPssKb` | {'int': 2978} |
| `kind` | {'str': 2978} |
| `memoryTuning` | {'bool': 2978} |
| `memoryWatchPssKb` | {'int': 2978} |
| `picomPssKb` | {'int': 2978} |
| `playwrightServerPssKb` | {'int': 2978} |
| `playwrightWorkerPssKb` | {'int': 2978} |
| `sandHostPssKb` | {'int': 2978} |
| `sessionSyncPssKb` | {'int': 2978} |
| `storeFusePssKb` | {'int': 2978} |
| `supervisorPssKb` | {'int': 2978} |
| `systemdJournaldPssKb` | {'int': 2978} |
| `systemdOtherPssKb` | {'int': 2978} |
| `trustAnchorsPssKb` | {'int': 2978} |
| `uaGovernorPssKb` | {'int': 2978} |
| `unrecognizedNodeProcesses` | {'int': 2978} |
| `unrecognizedNodePssKb` | {'int': 2978} |
| `unrecognizedOtherPssKb` | {'int': 2978} |
| `webBotAuthPssKb` | {'int': 2978} |
| `websockifyPssKb` | {'int': 2978} |
| `windowRouterPssKb` | {'int': 2978} |
| `x11vncPssKb` | {'int': 2978} |
| `xfcePanelPssKb` | {'int': 2978} |
| `xfwm4PssKb` | {'int': 2978} |
| `xvfbPssKb` | {'int': 2978} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 596} |
| `kind` | {'str': 596} |
| `source` | {'str': 596} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2978 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
