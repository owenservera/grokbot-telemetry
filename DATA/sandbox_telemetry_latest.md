# sandbox_telemetry_parse — 2026-12-31 06:13:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4247340 lines=6043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2741 |
| `process_role_sample` | 2741 |
| `store_fuse_start` | 549 |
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
| `chromeBrowserPssKb` | {'int': 2741} |
| `chromeGpuPssKb` | {'int': 2741} |
| `chromeOtherPssKb` | {'int': 2741} |
| `chromeProcesses` | {'int': 2741} |
| `chromeProfiles` | {'int': 2741} |
| `chromeRendererMaxPssKb` | {'int': 2741} |
| `chromeRendererPssKb` | {'int': 2741} |
| `chromeRenderers` | {'int': 2741} |
| `chromeTabs` | {'int': 2741} |
| `chromeTabsProbedProfiles` | {'int': 2741} |
| `chromeUtilityPssKb` | {'int': 2741} |
| `desktopPssKb` | {'int': 2741} |
| `hostPssKb` | {'int': 2741} |
| `initMode` | {'str': 2741} |
| `kind` | {'str': 2741} |
| `memAvailableKb` | {'int': 2741} |
| `memTotalKb` | {'int': 2741} |
| `memoryTuning` | {'bool': 2741} |
| `otherPssKb` | {'int': 2741} |
| `processes` | {'int': 2741} |
| `pssFallbackProcesses` | {'int': 2741} |
| `pssShmemKb` | {'int': 2741} |
| `shmemKb` | {'int': 2741} |
| `systemdProcesses` | {'int': 2741} |
| `systemdPssKb` | {'int': 2741} |
| `tmpfsDevShmKb` | {'int': 2741} |
| `tmpfsOtherKb` | {'int': 2741} |
| `tmpfsRunKb` | {'int': 2741} |
| `tmpfsRunUserKb` | {'int': 2741} |
| `tmpfsTailnetKb` | {'int': 2741} |
| `tmpfsTotalUsedKb` | {'int': 2741} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2741} |
| `boundedLogPssKb` | {'int': 2741} |
| `boxNodeOtherPssKb` | {'int': 2741} |
| `boxSystemPssKb` | {'int': 2741} |
| `cookiePersistPssKb` | {'int': 2741} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2741} |
| `desktopOtherPssKb` | {'int': 2741} |
| `egressTunnelPssKb` | {'int': 2741} |
| `execDaemonPrimaryPssKb` | {'int': 2741} |
| `execDaemonWindowProcesses` | {'int': 2741} |
| `execDaemonWindowPssKb` | {'int': 2741} |
| `exitWatchPssKb` | {'int': 2741} |
| `kind` | {'str': 2741} |
| `memoryTuning` | {'bool': 2741} |
| `memoryWatchPssKb` | {'int': 2741} |
| `picomPssKb` | {'int': 2741} |
| `playwrightServerPssKb` | {'int': 2741} |
| `playwrightWorkerPssKb` | {'int': 2741} |
| `sandHostPssKb` | {'int': 2741} |
| `sessionSyncPssKb` | {'int': 2741} |
| `storeFusePssKb` | {'int': 2741} |
| `supervisorPssKb` | {'int': 2741} |
| `systemdJournaldPssKb` | {'int': 2741} |
| `systemdOtherPssKb` | {'int': 2741} |
| `trustAnchorsPssKb` | {'int': 2741} |
| `uaGovernorPssKb` | {'int': 2741} |
| `unrecognizedNodeProcesses` | {'int': 2741} |
| `unrecognizedNodePssKb` | {'int': 2741} |
| `unrecognizedOtherPssKb` | {'int': 2741} |
| `webBotAuthPssKb` | {'int': 2741} |
| `websockifyPssKb` | {'int': 2741} |
| `windowRouterPssKb` | {'int': 2741} |
| `x11vncPssKb` | {'int': 2741} |
| `xfcePanelPssKb` | {'int': 2741} |
| `xfwm4PssKb` | {'int': 2741} |
| `xvfbPssKb` | {'int': 2741} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 549} |
| `kind` | {'str': 549} |
| `source` | {'str': 549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2741 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
