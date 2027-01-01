# sandbox_telemetry_parse — 2027-01-01 05:34:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5738798 lines=8194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3702 |
| `process_role_sample` | 3702 |
| `store_fuse_start` | 778 |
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
| `chromeBrowserPssKb` | {'int': 3702} |
| `chromeGpuPssKb` | {'int': 3702} |
| `chromeOtherPssKb` | {'int': 3702} |
| `chromeProcesses` | {'int': 3702} |
| `chromeProfiles` | {'int': 3702} |
| `chromeRendererMaxPssKb` | {'int': 3702} |
| `chromeRendererPssKb` | {'int': 3702} |
| `chromeRenderers` | {'int': 3702} |
| `chromeTabs` | {'int': 3702} |
| `chromeTabsProbedProfiles` | {'int': 3702} |
| `chromeUtilityPssKb` | {'int': 3702} |
| `desktopPssKb` | {'int': 3702} |
| `hostPssKb` | {'int': 3702} |
| `initMode` | {'str': 3702} |
| `kind` | {'str': 3702} |
| `memAvailableKb` | {'int': 3702} |
| `memTotalKb` | {'int': 3702} |
| `memoryTuning` | {'bool': 3702} |
| `otherPssKb` | {'int': 3702} |
| `processes` | {'int': 3702} |
| `pssFallbackProcesses` | {'int': 3702} |
| `pssShmemKb` | {'int': 3702} |
| `shmemKb` | {'int': 3702} |
| `systemdProcesses` | {'int': 3702} |
| `systemdPssKb` | {'int': 3702} |
| `tmpfsDevShmKb` | {'int': 3702} |
| `tmpfsOtherKb` | {'int': 3702} |
| `tmpfsRunKb` | {'int': 3702} |
| `tmpfsRunUserKb` | {'int': 3702} |
| `tmpfsTailnetKb` | {'int': 3702} |
| `tmpfsTotalUsedKb` | {'int': 3702} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3702} |
| `boundedLogPssKb` | {'int': 3702} |
| `boxNodeOtherPssKb` | {'int': 3702} |
| `boxSystemPssKb` | {'int': 3702} |
| `cookiePersistPssKb` | {'int': 3702} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3702} |
| `desktopOtherPssKb` | {'int': 3702} |
| `egressTunnelPssKb` | {'int': 3702} |
| `execDaemonPrimaryPssKb` | {'int': 3702} |
| `execDaemonWindowProcesses` | {'int': 3702} |
| `execDaemonWindowPssKb` | {'int': 3702} |
| `exitWatchPssKb` | {'int': 3702} |
| `kind` | {'str': 3702} |
| `memoryTuning` | {'bool': 3702} |
| `memoryWatchPssKb` | {'int': 3702} |
| `picomPssKb` | {'int': 3702} |
| `playwrightServerPssKb` | {'int': 3702} |
| `playwrightWorkerPssKb` | {'int': 3702} |
| `sandHostPssKb` | {'int': 3702} |
| `sessionSyncPssKb` | {'int': 3702} |
| `storeFusePssKb` | {'int': 3702} |
| `supervisorPssKb` | {'int': 3702} |
| `systemdJournaldPssKb` | {'int': 3702} |
| `systemdOtherPssKb` | {'int': 3702} |
| `trustAnchorsPssKb` | {'int': 3702} |
| `uaGovernorPssKb` | {'int': 3702} |
| `unrecognizedNodeProcesses` | {'int': 3702} |
| `unrecognizedNodePssKb` | {'int': 3702} |
| `unrecognizedOtherPssKb` | {'int': 3702} |
| `webBotAuthPssKb` | {'int': 3702} |
| `websockifyPssKb` | {'int': 3702} |
| `windowRouterPssKb` | {'int': 3702} |
| `x11vncPssKb` | {'int': 3702} |
| `xfcePanelPssKb` | {'int': 3702} |
| `xfwm4PssKb` | {'int': 3702} |
| `xvfbPssKb` | {'int': 3702} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 778} |
| `kind` | {'str': 778} |
| `source` | {'str': 778} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3702 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
