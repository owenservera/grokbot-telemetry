# sandbox_telemetry_parse — 2027-01-02 16:09:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7974711 lines=11391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5144 |
| `process_role_sample` | 5144 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5144} |
| `chromeGpuPssKb` | {'int': 5144} |
| `chromeOtherPssKb` | {'int': 5144} |
| `chromeProcesses` | {'int': 5144} |
| `chromeProfiles` | {'int': 5144} |
| `chromeRendererMaxPssKb` | {'int': 5144} |
| `chromeRendererPssKb` | {'int': 5144} |
| `chromeRenderers` | {'int': 5144} |
| `chromeTabs` | {'int': 5144} |
| `chromeTabsProbedProfiles` | {'int': 5144} |
| `chromeUtilityPssKb` | {'int': 5144} |
| `desktopPssKb` | {'int': 5144} |
| `hostPssKb` | {'int': 5144} |
| `initMode` | {'str': 5144} |
| `kind` | {'str': 5144} |
| `memAvailableKb` | {'int': 5144} |
| `memTotalKb` | {'int': 5144} |
| `memoryTuning` | {'bool': 5144} |
| `otherPssKb` | {'int': 5144} |
| `processes` | {'int': 5144} |
| `pssFallbackProcesses` | {'int': 5144} |
| `pssShmemKb` | {'int': 5144} |
| `shmemKb` | {'int': 5144} |
| `systemdProcesses` | {'int': 5144} |
| `systemdPssKb` | {'int': 5144} |
| `tmpfsDevShmKb` | {'int': 5144} |
| `tmpfsOtherKb` | {'int': 5144} |
| `tmpfsRunKb` | {'int': 5144} |
| `tmpfsRunUserKb` | {'int': 5144} |
| `tmpfsTailnetKb` | {'int': 5144} |
| `tmpfsTotalUsedKb` | {'int': 5144} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5144} |
| `boundedLogPssKb` | {'int': 5144} |
| `boxNodeOtherPssKb` | {'int': 5144} |
| `boxSystemPssKb` | {'int': 5144} |
| `cookiePersistPssKb` | {'int': 5144} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5144} |
| `desktopOtherPssKb` | {'int': 5144} |
| `egressTunnelPssKb` | {'int': 5144} |
| `execDaemonPrimaryPssKb` | {'int': 5144} |
| `execDaemonWindowProcesses` | {'int': 5144} |
| `execDaemonWindowPssKb` | {'int': 5144} |
| `exitWatchPssKb` | {'int': 5144} |
| `kind` | {'str': 5144} |
| `memoryTuning` | {'bool': 5144} |
| `memoryWatchPssKb` | {'int': 5144} |
| `picomPssKb` | {'int': 5144} |
| `playwrightServerPssKb` | {'int': 5144} |
| `playwrightWorkerPssKb` | {'int': 5144} |
| `sandHostPssKb` | {'int': 5144} |
| `sessionSyncPssKb` | {'int': 5144} |
| `storeFusePssKb` | {'int': 5144} |
| `supervisorPssKb` | {'int': 5144} |
| `systemdJournaldPssKb` | {'int': 5144} |
| `systemdOtherPssKb` | {'int': 5144} |
| `trustAnchorsPssKb` | {'int': 5144} |
| `uaGovernorPssKb` | {'int': 5144} |
| `unrecognizedNodeProcesses` | {'int': 5144} |
| `unrecognizedNodePssKb` | {'int': 5144} |
| `unrecognizedOtherPssKb` | {'int': 5144} |
| `webBotAuthPssKb` | {'int': 5144} |
| `websockifyPssKb` | {'int': 5144} |
| `windowRouterPssKb` | {'int': 5144} |
| `x11vncPssKb` | {'int': 5144} |
| `xfcePanelPssKb` | {'int': 5144} |
| `xfwm4PssKb` | {'int': 5144} |
| `xvfbPssKb` | {'int': 5144} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5144 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
