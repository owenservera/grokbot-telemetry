# sandbox_telemetry_parse — 2027-01-02 04:25:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7205817 lines=10296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4648 |
| `process_role_sample` | 4648 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4648} |
| `chromeGpuPssKb` | {'int': 4648} |
| `chromeOtherPssKb` | {'int': 4648} |
| `chromeProcesses` | {'int': 4648} |
| `chromeProfiles` | {'int': 4648} |
| `chromeRendererMaxPssKb` | {'int': 4648} |
| `chromeRendererPssKb` | {'int': 4648} |
| `chromeRenderers` | {'int': 4648} |
| `chromeTabs` | {'int': 4648} |
| `chromeTabsProbedProfiles` | {'int': 4648} |
| `chromeUtilityPssKb` | {'int': 4648} |
| `desktopPssKb` | {'int': 4648} |
| `hostPssKb` | {'int': 4648} |
| `initMode` | {'str': 4648} |
| `kind` | {'str': 4648} |
| `memAvailableKb` | {'int': 4648} |
| `memTotalKb` | {'int': 4648} |
| `memoryTuning` | {'bool': 4648} |
| `otherPssKb` | {'int': 4648} |
| `processes` | {'int': 4648} |
| `pssFallbackProcesses` | {'int': 4648} |
| `pssShmemKb` | {'int': 4648} |
| `shmemKb` | {'int': 4648} |
| `systemdProcesses` | {'int': 4648} |
| `systemdPssKb` | {'int': 4648} |
| `tmpfsDevShmKb` | {'int': 4648} |
| `tmpfsOtherKb` | {'int': 4648} |
| `tmpfsRunKb` | {'int': 4648} |
| `tmpfsRunUserKb` | {'int': 4648} |
| `tmpfsTailnetKb` | {'int': 4648} |
| `tmpfsTotalUsedKb` | {'int': 4648} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4648} |
| `boundedLogPssKb` | {'int': 4648} |
| `boxNodeOtherPssKb` | {'int': 4648} |
| `boxSystemPssKb` | {'int': 4648} |
| `cookiePersistPssKb` | {'int': 4648} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4648} |
| `desktopOtherPssKb` | {'int': 4648} |
| `egressTunnelPssKb` | {'int': 4648} |
| `execDaemonPrimaryPssKb` | {'int': 4648} |
| `execDaemonWindowProcesses` | {'int': 4648} |
| `execDaemonWindowPssKb` | {'int': 4648} |
| `exitWatchPssKb` | {'int': 4648} |
| `kind` | {'str': 4648} |
| `memoryTuning` | {'bool': 4648} |
| `memoryWatchPssKb` | {'int': 4648} |
| `picomPssKb` | {'int': 4648} |
| `playwrightServerPssKb` | {'int': 4648} |
| `playwrightWorkerPssKb` | {'int': 4648} |
| `sandHostPssKb` | {'int': 4648} |
| `sessionSyncPssKb` | {'int': 4648} |
| `storeFusePssKb` | {'int': 4648} |
| `supervisorPssKb` | {'int': 4648} |
| `systemdJournaldPssKb` | {'int': 4648} |
| `systemdOtherPssKb` | {'int': 4648} |
| `trustAnchorsPssKb` | {'int': 4648} |
| `uaGovernorPssKb` | {'int': 4648} |
| `unrecognizedNodeProcesses` | {'int': 4648} |
| `unrecognizedNodePssKb` | {'int': 4648} |
| `unrecognizedOtherPssKb` | {'int': 4648} |
| `webBotAuthPssKb` | {'int': 4648} |
| `websockifyPssKb` | {'int': 4648} |
| `windowRouterPssKb` | {'int': 4648} |
| `x11vncPssKb` | {'int': 4648} |
| `xfcePanelPssKb` | {'int': 4648} |
| `xfwm4PssKb` | {'int': 4648} |
| `xvfbPssKb` | {'int': 4648} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4648 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
