# sandbox_telemetry_parse — 2026-12-31 17:20:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4964007 lines=7072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3203 |
| `process_role_sample` | 3203 |
| `store_fuse_start` | 654 |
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
| `chromeBrowserPssKb` | {'int': 3203} |
| `chromeGpuPssKb` | {'int': 3203} |
| `chromeOtherPssKb` | {'int': 3203} |
| `chromeProcesses` | {'int': 3203} |
| `chromeProfiles` | {'int': 3203} |
| `chromeRendererMaxPssKb` | {'int': 3203} |
| `chromeRendererPssKb` | {'int': 3203} |
| `chromeRenderers` | {'int': 3203} |
| `chromeTabs` | {'int': 3203} |
| `chromeTabsProbedProfiles` | {'int': 3203} |
| `chromeUtilityPssKb` | {'int': 3203} |
| `desktopPssKb` | {'int': 3203} |
| `hostPssKb` | {'int': 3203} |
| `initMode` | {'str': 3203} |
| `kind` | {'str': 3203} |
| `memAvailableKb` | {'int': 3203} |
| `memTotalKb` | {'int': 3203} |
| `memoryTuning` | {'bool': 3203} |
| `otherPssKb` | {'int': 3203} |
| `processes` | {'int': 3203} |
| `pssFallbackProcesses` | {'int': 3203} |
| `pssShmemKb` | {'int': 3203} |
| `shmemKb` | {'int': 3203} |
| `systemdProcesses` | {'int': 3203} |
| `systemdPssKb` | {'int': 3203} |
| `tmpfsDevShmKb` | {'int': 3203} |
| `tmpfsOtherKb` | {'int': 3203} |
| `tmpfsRunKb` | {'int': 3203} |
| `tmpfsRunUserKb` | {'int': 3203} |
| `tmpfsTailnetKb` | {'int': 3203} |
| `tmpfsTotalUsedKb` | {'int': 3203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3203} |
| `boundedLogPssKb` | {'int': 3203} |
| `boxNodeOtherPssKb` | {'int': 3203} |
| `boxSystemPssKb` | {'int': 3203} |
| `cookiePersistPssKb` | {'int': 3203} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3203} |
| `desktopOtherPssKb` | {'int': 3203} |
| `egressTunnelPssKb` | {'int': 3203} |
| `execDaemonPrimaryPssKb` | {'int': 3203} |
| `execDaemonWindowProcesses` | {'int': 3203} |
| `execDaemonWindowPssKb` | {'int': 3203} |
| `exitWatchPssKb` | {'int': 3203} |
| `kind` | {'str': 3203} |
| `memoryTuning` | {'bool': 3203} |
| `memoryWatchPssKb` | {'int': 3203} |
| `picomPssKb` | {'int': 3203} |
| `playwrightServerPssKb` | {'int': 3203} |
| `playwrightWorkerPssKb` | {'int': 3203} |
| `sandHostPssKb` | {'int': 3203} |
| `sessionSyncPssKb` | {'int': 3203} |
| `storeFusePssKb` | {'int': 3203} |
| `supervisorPssKb` | {'int': 3203} |
| `systemdJournaldPssKb` | {'int': 3203} |
| `systemdOtherPssKb` | {'int': 3203} |
| `trustAnchorsPssKb` | {'int': 3203} |
| `uaGovernorPssKb` | {'int': 3203} |
| `unrecognizedNodeProcesses` | {'int': 3203} |
| `unrecognizedNodePssKb` | {'int': 3203} |
| `unrecognizedOtherPssKb` | {'int': 3203} |
| `webBotAuthPssKb` | {'int': 3203} |
| `websockifyPssKb` | {'int': 3203} |
| `windowRouterPssKb` | {'int': 3203} |
| `x11vncPssKb` | {'int': 3203} |
| `xfcePanelPssKb` | {'int': 3203} |
| `xfwm4PssKb` | {'int': 3203} |
| `xvfbPssKb` | {'int': 3203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 654} |
| `kind` | {'str': 654} |
| `source` | {'str': 654} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
