# sandbox_telemetry_parse — 2026-12-29 08:47:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1235697 lines=1764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 797 |
| `process_role_sample` | 797 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 797} |
| `chromeGpuPssKb` | {'int': 797} |
| `chromeOtherPssKb` | {'int': 797} |
| `chromeProcesses` | {'int': 797} |
| `chromeProfiles` | {'int': 797} |
| `chromeRendererMaxPssKb` | {'int': 797} |
| `chromeRendererPssKb` | {'int': 797} |
| `chromeRenderers` | {'int': 797} |
| `chromeTabs` | {'int': 797} |
| `chromeTabsProbedProfiles` | {'int': 797} |
| `chromeUtilityPssKb` | {'int': 797} |
| `desktopPssKb` | {'int': 797} |
| `hostPssKb` | {'int': 797} |
| `initMode` | {'str': 797} |
| `kind` | {'str': 797} |
| `memAvailableKb` | {'int': 797} |
| `memTotalKb` | {'int': 797} |
| `memoryTuning` | {'bool': 797} |
| `otherPssKb` | {'int': 797} |
| `processes` | {'int': 797} |
| `pssFallbackProcesses` | {'int': 797} |
| `pssShmemKb` | {'int': 797} |
| `shmemKb` | {'int': 797} |
| `systemdProcesses` | {'int': 797} |
| `systemdPssKb` | {'int': 797} |
| `tmpfsDevShmKb` | {'int': 797} |
| `tmpfsOtherKb` | {'int': 797} |
| `tmpfsRunKb` | {'int': 797} |
| `tmpfsRunUserKb` | {'int': 797} |
| `tmpfsTailnetKb` | {'int': 797} |
| `tmpfsTotalUsedKb` | {'int': 797} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 797} |
| `boundedLogPssKb` | {'int': 797} |
| `boxNodeOtherPssKb` | {'int': 797} |
| `boxSystemPssKb` | {'int': 797} |
| `cookiePersistPssKb` | {'int': 797} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 797} |
| `desktopOtherPssKb` | {'int': 797} |
| `egressTunnelPssKb` | {'int': 797} |
| `execDaemonPrimaryPssKb` | {'int': 797} |
| `execDaemonWindowProcesses` | {'int': 797} |
| `execDaemonWindowPssKb` | {'int': 797} |
| `exitWatchPssKb` | {'int': 797} |
| `kind` | {'str': 797} |
| `memoryTuning` | {'bool': 797} |
| `memoryWatchPssKb` | {'int': 797} |
| `picomPssKb` | {'int': 797} |
| `playwrightServerPssKb` | {'int': 797} |
| `playwrightWorkerPssKb` | {'int': 797} |
| `sandHostPssKb` | {'int': 797} |
| `sessionSyncPssKb` | {'int': 797} |
| `storeFusePssKb` | {'int': 797} |
| `supervisorPssKb` | {'int': 797} |
| `systemdJournaldPssKb` | {'int': 797} |
| `systemdOtherPssKb` | {'int': 797} |
| `trustAnchorsPssKb` | {'int': 797} |
| `uaGovernorPssKb` | {'int': 797} |
| `unrecognizedNodeProcesses` | {'int': 797} |
| `unrecognizedNodePssKb` | {'int': 797} |
| `unrecognizedOtherPssKb` | {'int': 797} |
| `webBotAuthPssKb` | {'int': 797} |
| `websockifyPssKb` | {'int': 797} |
| `windowRouterPssKb` | {'int': 797} |
| `x11vncPssKb` | {'int': 797} |
| `xfcePanelPssKb` | {'int': 797} |
| `xfwm4PssKb` | {'int': 797} |
| `xvfbPssKb` | {'int': 797} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=797 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
