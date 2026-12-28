# sandbox_telemetry_parse — 2026-12-28 19:56:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=374309 lines=543
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 241 |
| `process_role_sample` | 241 |
| `store_fuse_start` | 53 |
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
| `chromeBrowserPssKb` | {'int': 241} |
| `chromeGpuPssKb` | {'int': 241} |
| `chromeOtherPssKb` | {'int': 241} |
| `chromeProcesses` | {'int': 241} |
| `chromeProfiles` | {'int': 241} |
| `chromeRendererMaxPssKb` | {'int': 241} |
| `chromeRendererPssKb` | {'int': 241} |
| `chromeRenderers` | {'int': 241} |
| `chromeTabs` | {'int': 241} |
| `chromeTabsProbedProfiles` | {'int': 241} |
| `chromeUtilityPssKb` | {'int': 241} |
| `desktopPssKb` | {'int': 241} |
| `hostPssKb` | {'int': 241} |
| `initMode` | {'str': 241} |
| `kind` | {'str': 241} |
| `memAvailableKb` | {'int': 241} |
| `memTotalKb` | {'int': 241} |
| `memoryTuning` | {'bool': 241} |
| `otherPssKb` | {'int': 241} |
| `processes` | {'int': 241} |
| `pssFallbackProcesses` | {'int': 241} |
| `pssShmemKb` | {'int': 241} |
| `shmemKb` | {'int': 241} |
| `systemdProcesses` | {'int': 241} |
| `systemdPssKb` | {'int': 241} |
| `tmpfsDevShmKb` | {'int': 241} |
| `tmpfsOtherKb` | {'int': 241} |
| `tmpfsRunKb` | {'int': 241} |
| `tmpfsRunUserKb` | {'int': 241} |
| `tmpfsTailnetKb` | {'int': 241} |
| `tmpfsTotalUsedKb` | {'int': 241} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 241} |
| `boundedLogPssKb` | {'int': 241} |
| `boxNodeOtherPssKb` | {'int': 241} |
| `boxSystemPssKb` | {'int': 241} |
| `cookiePersistPssKb` | {'int': 241} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 241} |
| `desktopOtherPssKb` | {'int': 241} |
| `egressTunnelPssKb` | {'int': 241} |
| `execDaemonPrimaryPssKb` | {'int': 241} |
| `execDaemonWindowProcesses` | {'int': 241} |
| `execDaemonWindowPssKb` | {'int': 241} |
| `exitWatchPssKb` | {'int': 241} |
| `kind` | {'str': 241} |
| `memoryTuning` | {'bool': 241} |
| `memoryWatchPssKb` | {'int': 241} |
| `picomPssKb` | {'int': 241} |
| `playwrightServerPssKb` | {'int': 241} |
| `playwrightWorkerPssKb` | {'int': 241} |
| `sandHostPssKb` | {'int': 241} |
| `sessionSyncPssKb` | {'int': 241} |
| `storeFusePssKb` | {'int': 241} |
| `supervisorPssKb` | {'int': 241} |
| `systemdJournaldPssKb` | {'int': 241} |
| `systemdOtherPssKb` | {'int': 241} |
| `trustAnchorsPssKb` | {'int': 241} |
| `uaGovernorPssKb` | {'int': 241} |
| `unrecognizedNodeProcesses` | {'int': 241} |
| `unrecognizedNodePssKb` | {'int': 241} |
| `unrecognizedOtherPssKb` | {'int': 241} |
| `webBotAuthPssKb` | {'int': 241} |
| `websockifyPssKb` | {'int': 241} |
| `windowRouterPssKb` | {'int': 241} |
| `x11vncPssKb` | {'int': 241} |
| `xfcePanelPssKb` | {'int': 241} |
| `xfwm4PssKb` | {'int': 241} |
| `xvfbPssKb` | {'int': 241} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 53} |
| `kind` | {'str': 53} |
| `source` | {'str': 53} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=241 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
