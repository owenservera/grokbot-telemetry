# sandbox_telemetry_parse — 2026-12-31 08:24:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4383718 lines=6237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2829 |
| `process_role_sample` | 2829 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2829} |
| `chromeGpuPssKb` | {'int': 2829} |
| `chromeOtherPssKb` | {'int': 2829} |
| `chromeProcesses` | {'int': 2829} |
| `chromeProfiles` | {'int': 2829} |
| `chromeRendererMaxPssKb` | {'int': 2829} |
| `chromeRendererPssKb` | {'int': 2829} |
| `chromeRenderers` | {'int': 2829} |
| `chromeTabs` | {'int': 2829} |
| `chromeTabsProbedProfiles` | {'int': 2829} |
| `chromeUtilityPssKb` | {'int': 2829} |
| `desktopPssKb` | {'int': 2829} |
| `hostPssKb` | {'int': 2829} |
| `initMode` | {'str': 2829} |
| `kind` | {'str': 2829} |
| `memAvailableKb` | {'int': 2829} |
| `memTotalKb` | {'int': 2829} |
| `memoryTuning` | {'bool': 2829} |
| `otherPssKb` | {'int': 2829} |
| `processes` | {'int': 2829} |
| `pssFallbackProcesses` | {'int': 2829} |
| `pssShmemKb` | {'int': 2829} |
| `shmemKb` | {'int': 2829} |
| `systemdProcesses` | {'int': 2829} |
| `systemdPssKb` | {'int': 2829} |
| `tmpfsDevShmKb` | {'int': 2829} |
| `tmpfsOtherKb` | {'int': 2829} |
| `tmpfsRunKb` | {'int': 2829} |
| `tmpfsRunUserKb` | {'int': 2829} |
| `tmpfsTailnetKb` | {'int': 2829} |
| `tmpfsTotalUsedKb` | {'int': 2829} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2829} |
| `boundedLogPssKb` | {'int': 2829} |
| `boxNodeOtherPssKb` | {'int': 2829} |
| `boxSystemPssKb` | {'int': 2829} |
| `cookiePersistPssKb` | {'int': 2829} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2829} |
| `desktopOtherPssKb` | {'int': 2829} |
| `egressTunnelPssKb` | {'int': 2829} |
| `execDaemonPrimaryPssKb` | {'int': 2829} |
| `execDaemonWindowProcesses` | {'int': 2829} |
| `execDaemonWindowPssKb` | {'int': 2829} |
| `exitWatchPssKb` | {'int': 2829} |
| `kind` | {'str': 2829} |
| `memoryTuning` | {'bool': 2829} |
| `memoryWatchPssKb` | {'int': 2829} |
| `picomPssKb` | {'int': 2829} |
| `playwrightServerPssKb` | {'int': 2829} |
| `playwrightWorkerPssKb` | {'int': 2829} |
| `sandHostPssKb` | {'int': 2829} |
| `sessionSyncPssKb` | {'int': 2829} |
| `storeFusePssKb` | {'int': 2829} |
| `supervisorPssKb` | {'int': 2829} |
| `systemdJournaldPssKb` | {'int': 2829} |
| `systemdOtherPssKb` | {'int': 2829} |
| `trustAnchorsPssKb` | {'int': 2829} |
| `uaGovernorPssKb` | {'int': 2829} |
| `unrecognizedNodeProcesses` | {'int': 2829} |
| `unrecognizedNodePssKb` | {'int': 2829} |
| `unrecognizedOtherPssKb` | {'int': 2829} |
| `webBotAuthPssKb` | {'int': 2829} |
| `websockifyPssKb` | {'int': 2829} |
| `windowRouterPssKb` | {'int': 2829} |
| `x11vncPssKb` | {'int': 2829} |
| `xfcePanelPssKb` | {'int': 2829} |
| `xfwm4PssKb` | {'int': 2829} |
| `xvfbPssKb` | {'int': 2829} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2829 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
