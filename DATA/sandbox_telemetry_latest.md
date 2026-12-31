# sandbox_telemetry_parse — 2026-12-31 13:25:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4717053 lines=6713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3044 |
| `process_role_sample` | 3044 |
| `store_fuse_start` | 613 |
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
| `chromeBrowserPssKb` | {'int': 3044} |
| `chromeGpuPssKb` | {'int': 3044} |
| `chromeOtherPssKb` | {'int': 3044} |
| `chromeProcesses` | {'int': 3044} |
| `chromeProfiles` | {'int': 3044} |
| `chromeRendererMaxPssKb` | {'int': 3044} |
| `chromeRendererPssKb` | {'int': 3044} |
| `chromeRenderers` | {'int': 3044} |
| `chromeTabs` | {'int': 3044} |
| `chromeTabsProbedProfiles` | {'int': 3044} |
| `chromeUtilityPssKb` | {'int': 3044} |
| `desktopPssKb` | {'int': 3044} |
| `hostPssKb` | {'int': 3044} |
| `initMode` | {'str': 3044} |
| `kind` | {'str': 3044} |
| `memAvailableKb` | {'int': 3044} |
| `memTotalKb` | {'int': 3044} |
| `memoryTuning` | {'bool': 3044} |
| `otherPssKb` | {'int': 3044} |
| `processes` | {'int': 3044} |
| `pssFallbackProcesses` | {'int': 3044} |
| `pssShmemKb` | {'int': 3044} |
| `shmemKb` | {'int': 3044} |
| `systemdProcesses` | {'int': 3044} |
| `systemdPssKb` | {'int': 3044} |
| `tmpfsDevShmKb` | {'int': 3044} |
| `tmpfsOtherKb` | {'int': 3044} |
| `tmpfsRunKb` | {'int': 3044} |
| `tmpfsRunUserKb` | {'int': 3044} |
| `tmpfsTailnetKb` | {'int': 3044} |
| `tmpfsTotalUsedKb` | {'int': 3044} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3044} |
| `boundedLogPssKb` | {'int': 3044} |
| `boxNodeOtherPssKb` | {'int': 3044} |
| `boxSystemPssKb` | {'int': 3044} |
| `cookiePersistPssKb` | {'int': 3044} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3044} |
| `desktopOtherPssKb` | {'int': 3044} |
| `egressTunnelPssKb` | {'int': 3044} |
| `execDaemonPrimaryPssKb` | {'int': 3044} |
| `execDaemonWindowProcesses` | {'int': 3044} |
| `execDaemonWindowPssKb` | {'int': 3044} |
| `exitWatchPssKb` | {'int': 3044} |
| `kind` | {'str': 3044} |
| `memoryTuning` | {'bool': 3044} |
| `memoryWatchPssKb` | {'int': 3044} |
| `picomPssKb` | {'int': 3044} |
| `playwrightServerPssKb` | {'int': 3044} |
| `playwrightWorkerPssKb` | {'int': 3044} |
| `sandHostPssKb` | {'int': 3044} |
| `sessionSyncPssKb` | {'int': 3044} |
| `storeFusePssKb` | {'int': 3044} |
| `supervisorPssKb` | {'int': 3044} |
| `systemdJournaldPssKb` | {'int': 3044} |
| `systemdOtherPssKb` | {'int': 3044} |
| `trustAnchorsPssKb` | {'int': 3044} |
| `uaGovernorPssKb` | {'int': 3044} |
| `unrecognizedNodeProcesses` | {'int': 3044} |
| `unrecognizedNodePssKb` | {'int': 3044} |
| `unrecognizedOtherPssKb` | {'int': 3044} |
| `webBotAuthPssKb` | {'int': 3044} |
| `websockifyPssKb` | {'int': 3044} |
| `windowRouterPssKb` | {'int': 3044} |
| `x11vncPssKb` | {'int': 3044} |
| `xfcePanelPssKb` | {'int': 3044} |
| `xfwm4PssKb` | {'int': 3044} |
| `xvfbPssKb` | {'int': 3044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 613} |
| `kind` | {'str': 613} |
| `source` | {'str': 613} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3044 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
