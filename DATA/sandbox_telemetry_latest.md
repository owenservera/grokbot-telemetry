# sandbox_telemetry_parse — 2026-12-31 07:29:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4327953 lines=6158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2793 |
| `process_role_sample` | 2793 |
| `store_fuse_start` | 560 |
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
| `chromeBrowserPssKb` | {'int': 2793} |
| `chromeGpuPssKb` | {'int': 2793} |
| `chromeOtherPssKb` | {'int': 2793} |
| `chromeProcesses` | {'int': 2793} |
| `chromeProfiles` | {'int': 2793} |
| `chromeRendererMaxPssKb` | {'int': 2793} |
| `chromeRendererPssKb` | {'int': 2793} |
| `chromeRenderers` | {'int': 2793} |
| `chromeTabs` | {'int': 2793} |
| `chromeTabsProbedProfiles` | {'int': 2793} |
| `chromeUtilityPssKb` | {'int': 2793} |
| `desktopPssKb` | {'int': 2793} |
| `hostPssKb` | {'int': 2793} |
| `initMode` | {'str': 2793} |
| `kind` | {'str': 2793} |
| `memAvailableKb` | {'int': 2793} |
| `memTotalKb` | {'int': 2793} |
| `memoryTuning` | {'bool': 2793} |
| `otherPssKb` | {'int': 2793} |
| `processes` | {'int': 2793} |
| `pssFallbackProcesses` | {'int': 2793} |
| `pssShmemKb` | {'int': 2793} |
| `shmemKb` | {'int': 2793} |
| `systemdProcesses` | {'int': 2793} |
| `systemdPssKb` | {'int': 2793} |
| `tmpfsDevShmKb` | {'int': 2793} |
| `tmpfsOtherKb` | {'int': 2793} |
| `tmpfsRunKb` | {'int': 2793} |
| `tmpfsRunUserKb` | {'int': 2793} |
| `tmpfsTailnetKb` | {'int': 2793} |
| `tmpfsTotalUsedKb` | {'int': 2793} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2793} |
| `boundedLogPssKb` | {'int': 2793} |
| `boxNodeOtherPssKb` | {'int': 2793} |
| `boxSystemPssKb` | {'int': 2793} |
| `cookiePersistPssKb` | {'int': 2793} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2793} |
| `desktopOtherPssKb` | {'int': 2793} |
| `egressTunnelPssKb` | {'int': 2793} |
| `execDaemonPrimaryPssKb` | {'int': 2793} |
| `execDaemonWindowProcesses` | {'int': 2793} |
| `execDaemonWindowPssKb` | {'int': 2793} |
| `exitWatchPssKb` | {'int': 2793} |
| `kind` | {'str': 2793} |
| `memoryTuning` | {'bool': 2793} |
| `memoryWatchPssKb` | {'int': 2793} |
| `picomPssKb` | {'int': 2793} |
| `playwrightServerPssKb` | {'int': 2793} |
| `playwrightWorkerPssKb` | {'int': 2793} |
| `sandHostPssKb` | {'int': 2793} |
| `sessionSyncPssKb` | {'int': 2793} |
| `storeFusePssKb` | {'int': 2793} |
| `supervisorPssKb` | {'int': 2793} |
| `systemdJournaldPssKb` | {'int': 2793} |
| `systemdOtherPssKb` | {'int': 2793} |
| `trustAnchorsPssKb` | {'int': 2793} |
| `uaGovernorPssKb` | {'int': 2793} |
| `unrecognizedNodeProcesses` | {'int': 2793} |
| `unrecognizedNodePssKb` | {'int': 2793} |
| `unrecognizedOtherPssKb` | {'int': 2793} |
| `webBotAuthPssKb` | {'int': 2793} |
| `websockifyPssKb` | {'int': 2793} |
| `windowRouterPssKb` | {'int': 2793} |
| `x11vncPssKb` | {'int': 2793} |
| `xfcePanelPssKb` | {'int': 2793} |
| `xfwm4PssKb` | {'int': 2793} |
| `xvfbPssKb` | {'int': 2793} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 560} |
| `kind` | {'str': 560} |
| `source` | {'str': 560} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2793 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
