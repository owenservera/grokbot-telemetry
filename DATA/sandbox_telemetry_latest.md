# sandbox_telemetry_parse — 2026-12-29 23:02:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2192217 lines=3115
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1415 |
| `process_role_sample` | 1415 |
| `store_fuse_start` | 277 |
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
| `chromeBrowserPssKb` | {'int': 1415} |
| `chromeGpuPssKb` | {'int': 1415} |
| `chromeOtherPssKb` | {'int': 1415} |
| `chromeProcesses` | {'int': 1415} |
| `chromeProfiles` | {'int': 1415} |
| `chromeRendererMaxPssKb` | {'int': 1415} |
| `chromeRendererPssKb` | {'int': 1415} |
| `chromeRenderers` | {'int': 1415} |
| `chromeTabs` | {'int': 1415} |
| `chromeTabsProbedProfiles` | {'int': 1415} |
| `chromeUtilityPssKb` | {'int': 1415} |
| `desktopPssKb` | {'int': 1415} |
| `hostPssKb` | {'int': 1415} |
| `initMode` | {'str': 1415} |
| `kind` | {'str': 1415} |
| `memAvailableKb` | {'int': 1415} |
| `memTotalKb` | {'int': 1415} |
| `memoryTuning` | {'bool': 1415} |
| `otherPssKb` | {'int': 1415} |
| `processes` | {'int': 1415} |
| `pssFallbackProcesses` | {'int': 1415} |
| `pssShmemKb` | {'int': 1415} |
| `shmemKb` | {'int': 1415} |
| `systemdProcesses` | {'int': 1415} |
| `systemdPssKb` | {'int': 1415} |
| `tmpfsDevShmKb` | {'int': 1415} |
| `tmpfsOtherKb` | {'int': 1415} |
| `tmpfsRunKb` | {'int': 1415} |
| `tmpfsRunUserKb` | {'int': 1415} |
| `tmpfsTailnetKb` | {'int': 1415} |
| `tmpfsTotalUsedKb` | {'int': 1415} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1415} |
| `boundedLogPssKb` | {'int': 1415} |
| `boxNodeOtherPssKb` | {'int': 1415} |
| `boxSystemPssKb` | {'int': 1415} |
| `cookiePersistPssKb` | {'int': 1415} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1415} |
| `desktopOtherPssKb` | {'int': 1415} |
| `egressTunnelPssKb` | {'int': 1415} |
| `execDaemonPrimaryPssKb` | {'int': 1415} |
| `execDaemonWindowProcesses` | {'int': 1415} |
| `execDaemonWindowPssKb` | {'int': 1415} |
| `exitWatchPssKb` | {'int': 1415} |
| `kind` | {'str': 1415} |
| `memoryTuning` | {'bool': 1415} |
| `memoryWatchPssKb` | {'int': 1415} |
| `picomPssKb` | {'int': 1415} |
| `playwrightServerPssKb` | {'int': 1415} |
| `playwrightWorkerPssKb` | {'int': 1415} |
| `sandHostPssKb` | {'int': 1415} |
| `sessionSyncPssKb` | {'int': 1415} |
| `storeFusePssKb` | {'int': 1415} |
| `supervisorPssKb` | {'int': 1415} |
| `systemdJournaldPssKb` | {'int': 1415} |
| `systemdOtherPssKb` | {'int': 1415} |
| `trustAnchorsPssKb` | {'int': 1415} |
| `uaGovernorPssKb` | {'int': 1415} |
| `unrecognizedNodeProcesses` | {'int': 1415} |
| `unrecognizedNodePssKb` | {'int': 1415} |
| `unrecognizedOtherPssKb` | {'int': 1415} |
| `webBotAuthPssKb` | {'int': 1415} |
| `websockifyPssKb` | {'int': 1415} |
| `windowRouterPssKb` | {'int': 1415} |
| `x11vncPssKb` | {'int': 1415} |
| `xfcePanelPssKb` | {'int': 1415} |
| `xfwm4PssKb` | {'int': 1415} |
| `xvfbPssKb` | {'int': 1415} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 277} |
| `kind` | {'str': 277} |
| `source` | {'str': 277} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1415 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
