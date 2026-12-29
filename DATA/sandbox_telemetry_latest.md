# sandbox_telemetry_parse — 2026-12-29 10:49:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1384134 lines=1972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 893 |
| `process_role_sample` | 893 |
| `store_fuse_start` | 178 |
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
| `chromeBrowserPssKb` | {'int': 893} |
| `chromeGpuPssKb` | {'int': 893} |
| `chromeOtherPssKb` | {'int': 893} |
| `chromeProcesses` | {'int': 893} |
| `chromeProfiles` | {'int': 893} |
| `chromeRendererMaxPssKb` | {'int': 893} |
| `chromeRendererPssKb` | {'int': 893} |
| `chromeRenderers` | {'int': 893} |
| `chromeTabs` | {'int': 893} |
| `chromeTabsProbedProfiles` | {'int': 893} |
| `chromeUtilityPssKb` | {'int': 893} |
| `desktopPssKb` | {'int': 893} |
| `hostPssKb` | {'int': 893} |
| `initMode` | {'str': 893} |
| `kind` | {'str': 893} |
| `memAvailableKb` | {'int': 893} |
| `memTotalKb` | {'int': 893} |
| `memoryTuning` | {'bool': 893} |
| `otherPssKb` | {'int': 893} |
| `processes` | {'int': 893} |
| `pssFallbackProcesses` | {'int': 893} |
| `pssShmemKb` | {'int': 893} |
| `shmemKb` | {'int': 893} |
| `systemdProcesses` | {'int': 893} |
| `systemdPssKb` | {'int': 893} |
| `tmpfsDevShmKb` | {'int': 893} |
| `tmpfsOtherKb` | {'int': 893} |
| `tmpfsRunKb` | {'int': 893} |
| `tmpfsRunUserKb` | {'int': 893} |
| `tmpfsTailnetKb` | {'int': 893} |
| `tmpfsTotalUsedKb` | {'int': 893} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 893} |
| `boundedLogPssKb` | {'int': 893} |
| `boxNodeOtherPssKb` | {'int': 893} |
| `boxSystemPssKb` | {'int': 893} |
| `cookiePersistPssKb` | {'int': 893} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 893} |
| `desktopOtherPssKb` | {'int': 893} |
| `egressTunnelPssKb` | {'int': 893} |
| `execDaemonPrimaryPssKb` | {'int': 893} |
| `execDaemonWindowProcesses` | {'int': 893} |
| `execDaemonWindowPssKb` | {'int': 893} |
| `exitWatchPssKb` | {'int': 893} |
| `kind` | {'str': 893} |
| `memoryTuning` | {'bool': 893} |
| `memoryWatchPssKb` | {'int': 893} |
| `picomPssKb` | {'int': 893} |
| `playwrightServerPssKb` | {'int': 893} |
| `playwrightWorkerPssKb` | {'int': 893} |
| `sandHostPssKb` | {'int': 893} |
| `sessionSyncPssKb` | {'int': 893} |
| `storeFusePssKb` | {'int': 893} |
| `supervisorPssKb` | {'int': 893} |
| `systemdJournaldPssKb` | {'int': 893} |
| `systemdOtherPssKb` | {'int': 893} |
| `trustAnchorsPssKb` | {'int': 893} |
| `uaGovernorPssKb` | {'int': 893} |
| `unrecognizedNodeProcesses` | {'int': 893} |
| `unrecognizedNodePssKb` | {'int': 893} |
| `unrecognizedOtherPssKb` | {'int': 893} |
| `webBotAuthPssKb` | {'int': 893} |
| `websockifyPssKb` | {'int': 893} |
| `windowRouterPssKb` | {'int': 893} |
| `x11vncPssKb` | {'int': 893} |
| `xfcePanelPssKb` | {'int': 893} |
| `xfwm4PssKb` | {'int': 893} |
| `xvfbPssKb` | {'int': 893} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 178} |
| `kind` | {'str': 178} |
| `source` | {'str': 178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=893 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
