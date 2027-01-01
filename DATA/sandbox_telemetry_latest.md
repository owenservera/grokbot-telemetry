# sandbox_telemetry_parse — 2027-01-01 01:03:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5448215 lines=7771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3515 |
| `process_role_sample` | 3515 |
| `store_fuse_start` | 729 |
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
| `chromeBrowserPssKb` | {'int': 3515} |
| `chromeGpuPssKb` | {'int': 3515} |
| `chromeOtherPssKb` | {'int': 3515} |
| `chromeProcesses` | {'int': 3515} |
| `chromeProfiles` | {'int': 3515} |
| `chromeRendererMaxPssKb` | {'int': 3515} |
| `chromeRendererPssKb` | {'int': 3515} |
| `chromeRenderers` | {'int': 3515} |
| `chromeTabs` | {'int': 3515} |
| `chromeTabsProbedProfiles` | {'int': 3515} |
| `chromeUtilityPssKb` | {'int': 3515} |
| `desktopPssKb` | {'int': 3515} |
| `hostPssKb` | {'int': 3515} |
| `initMode` | {'str': 3515} |
| `kind` | {'str': 3515} |
| `memAvailableKb` | {'int': 3515} |
| `memTotalKb` | {'int': 3515} |
| `memoryTuning` | {'bool': 3515} |
| `otherPssKb` | {'int': 3515} |
| `processes` | {'int': 3515} |
| `pssFallbackProcesses` | {'int': 3515} |
| `pssShmemKb` | {'int': 3515} |
| `shmemKb` | {'int': 3515} |
| `systemdProcesses` | {'int': 3515} |
| `systemdPssKb` | {'int': 3515} |
| `tmpfsDevShmKb` | {'int': 3515} |
| `tmpfsOtherKb` | {'int': 3515} |
| `tmpfsRunKb` | {'int': 3515} |
| `tmpfsRunUserKb` | {'int': 3515} |
| `tmpfsTailnetKb` | {'int': 3515} |
| `tmpfsTotalUsedKb` | {'int': 3515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3515} |
| `boundedLogPssKb` | {'int': 3515} |
| `boxNodeOtherPssKb` | {'int': 3515} |
| `boxSystemPssKb` | {'int': 3515} |
| `cookiePersistPssKb` | {'int': 3515} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3515} |
| `desktopOtherPssKb` | {'int': 3515} |
| `egressTunnelPssKb` | {'int': 3515} |
| `execDaemonPrimaryPssKb` | {'int': 3515} |
| `execDaemonWindowProcesses` | {'int': 3515} |
| `execDaemonWindowPssKb` | {'int': 3515} |
| `exitWatchPssKb` | {'int': 3515} |
| `kind` | {'str': 3515} |
| `memoryTuning` | {'bool': 3515} |
| `memoryWatchPssKb` | {'int': 3515} |
| `picomPssKb` | {'int': 3515} |
| `playwrightServerPssKb` | {'int': 3515} |
| `playwrightWorkerPssKb` | {'int': 3515} |
| `sandHostPssKb` | {'int': 3515} |
| `sessionSyncPssKb` | {'int': 3515} |
| `storeFusePssKb` | {'int': 3515} |
| `supervisorPssKb` | {'int': 3515} |
| `systemdJournaldPssKb` | {'int': 3515} |
| `systemdOtherPssKb` | {'int': 3515} |
| `trustAnchorsPssKb` | {'int': 3515} |
| `uaGovernorPssKb` | {'int': 3515} |
| `unrecognizedNodeProcesses` | {'int': 3515} |
| `unrecognizedNodePssKb` | {'int': 3515} |
| `unrecognizedOtherPssKb` | {'int': 3515} |
| `webBotAuthPssKb` | {'int': 3515} |
| `websockifyPssKb` | {'int': 3515} |
| `windowRouterPssKb` | {'int': 3515} |
| `x11vncPssKb` | {'int': 3515} |
| `xfcePanelPssKb` | {'int': 3515} |
| `xfwm4PssKb` | {'int': 3515} |
| `xvfbPssKb` | {'int': 3515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 729} |
| `kind` | {'str': 729} |
| `source` | {'str': 729} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
