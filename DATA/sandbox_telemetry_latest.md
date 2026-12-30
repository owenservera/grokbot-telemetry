# sandbox_telemetry_parse — 2026-12-30 23:28:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3817690 lines=5426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2464 |
| `process_role_sample` | 2464 |
| `store_fuse_start` | 486 |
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
| `chromeBrowserPssKb` | {'int': 2464} |
| `chromeGpuPssKb` | {'int': 2464} |
| `chromeOtherPssKb` | {'int': 2464} |
| `chromeProcesses` | {'int': 2464} |
| `chromeProfiles` | {'int': 2464} |
| `chromeRendererMaxPssKb` | {'int': 2464} |
| `chromeRendererPssKb` | {'int': 2464} |
| `chromeRenderers` | {'int': 2464} |
| `chromeTabs` | {'int': 2464} |
| `chromeTabsProbedProfiles` | {'int': 2464} |
| `chromeUtilityPssKb` | {'int': 2464} |
| `desktopPssKb` | {'int': 2464} |
| `hostPssKb` | {'int': 2464} |
| `initMode` | {'str': 2464} |
| `kind` | {'str': 2464} |
| `memAvailableKb` | {'int': 2464} |
| `memTotalKb` | {'int': 2464} |
| `memoryTuning` | {'bool': 2464} |
| `otherPssKb` | {'int': 2464} |
| `processes` | {'int': 2464} |
| `pssFallbackProcesses` | {'int': 2464} |
| `pssShmemKb` | {'int': 2464} |
| `shmemKb` | {'int': 2464} |
| `systemdProcesses` | {'int': 2464} |
| `systemdPssKb` | {'int': 2464} |
| `tmpfsDevShmKb` | {'int': 2464} |
| `tmpfsOtherKb` | {'int': 2464} |
| `tmpfsRunKb` | {'int': 2464} |
| `tmpfsRunUserKb` | {'int': 2464} |
| `tmpfsTailnetKb` | {'int': 2464} |
| `tmpfsTotalUsedKb` | {'int': 2464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2464} |
| `boundedLogPssKb` | {'int': 2464} |
| `boxNodeOtherPssKb` | {'int': 2464} |
| `boxSystemPssKb` | {'int': 2464} |
| `cookiePersistPssKb` | {'int': 2464} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2464} |
| `desktopOtherPssKb` | {'int': 2464} |
| `egressTunnelPssKb` | {'int': 2464} |
| `execDaemonPrimaryPssKb` | {'int': 2464} |
| `execDaemonWindowProcesses` | {'int': 2464} |
| `execDaemonWindowPssKb` | {'int': 2464} |
| `exitWatchPssKb` | {'int': 2464} |
| `kind` | {'str': 2464} |
| `memoryTuning` | {'bool': 2464} |
| `memoryWatchPssKb` | {'int': 2464} |
| `picomPssKb` | {'int': 2464} |
| `playwrightServerPssKb` | {'int': 2464} |
| `playwrightWorkerPssKb` | {'int': 2464} |
| `sandHostPssKb` | {'int': 2464} |
| `sessionSyncPssKb` | {'int': 2464} |
| `storeFusePssKb` | {'int': 2464} |
| `supervisorPssKb` | {'int': 2464} |
| `systemdJournaldPssKb` | {'int': 2464} |
| `systemdOtherPssKb` | {'int': 2464} |
| `trustAnchorsPssKb` | {'int': 2464} |
| `uaGovernorPssKb` | {'int': 2464} |
| `unrecognizedNodeProcesses` | {'int': 2464} |
| `unrecognizedNodePssKb` | {'int': 2464} |
| `unrecognizedOtherPssKb` | {'int': 2464} |
| `webBotAuthPssKb` | {'int': 2464} |
| `websockifyPssKb` | {'int': 2464} |
| `windowRouterPssKb` | {'int': 2464} |
| `x11vncPssKb` | {'int': 2464} |
| `xfcePanelPssKb` | {'int': 2464} |
| `xfwm4PssKb` | {'int': 2464} |
| `xvfbPssKb` | {'int': 2464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 486} |
| `kind` | {'str': 486} |
| `source` | {'str': 486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
