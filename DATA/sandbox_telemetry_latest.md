# sandbox_telemetry_parse — 2027-01-02 00:17:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6923968 lines=9897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4466 |
| `process_role_sample` | 4466 |
| `store_fuse_start` | 953 |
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
| `chromeBrowserPssKb` | {'int': 4466} |
| `chromeGpuPssKb` | {'int': 4466} |
| `chromeOtherPssKb` | {'int': 4466} |
| `chromeProcesses` | {'int': 4466} |
| `chromeProfiles` | {'int': 4466} |
| `chromeRendererMaxPssKb` | {'int': 4466} |
| `chromeRendererPssKb` | {'int': 4466} |
| `chromeRenderers` | {'int': 4466} |
| `chromeTabs` | {'int': 4466} |
| `chromeTabsProbedProfiles` | {'int': 4466} |
| `chromeUtilityPssKb` | {'int': 4466} |
| `desktopPssKb` | {'int': 4466} |
| `hostPssKb` | {'int': 4466} |
| `initMode` | {'str': 4466} |
| `kind` | {'str': 4466} |
| `memAvailableKb` | {'int': 4466} |
| `memTotalKb` | {'int': 4466} |
| `memoryTuning` | {'bool': 4466} |
| `otherPssKb` | {'int': 4466} |
| `processes` | {'int': 4466} |
| `pssFallbackProcesses` | {'int': 4466} |
| `pssShmemKb` | {'int': 4466} |
| `shmemKb` | {'int': 4466} |
| `systemdProcesses` | {'int': 4466} |
| `systemdPssKb` | {'int': 4466} |
| `tmpfsDevShmKb` | {'int': 4466} |
| `tmpfsOtherKb` | {'int': 4466} |
| `tmpfsRunKb` | {'int': 4466} |
| `tmpfsRunUserKb` | {'int': 4466} |
| `tmpfsTailnetKb` | {'int': 4466} |
| `tmpfsTotalUsedKb` | {'int': 4466} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4466} |
| `boundedLogPssKb` | {'int': 4466} |
| `boxNodeOtherPssKb` | {'int': 4466} |
| `boxSystemPssKb` | {'int': 4466} |
| `cookiePersistPssKb` | {'int': 4466} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4466} |
| `desktopOtherPssKb` | {'int': 4466} |
| `egressTunnelPssKb` | {'int': 4466} |
| `execDaemonPrimaryPssKb` | {'int': 4466} |
| `execDaemonWindowProcesses` | {'int': 4466} |
| `execDaemonWindowPssKb` | {'int': 4466} |
| `exitWatchPssKb` | {'int': 4466} |
| `kind` | {'str': 4466} |
| `memoryTuning` | {'bool': 4466} |
| `memoryWatchPssKb` | {'int': 4466} |
| `picomPssKb` | {'int': 4466} |
| `playwrightServerPssKb` | {'int': 4466} |
| `playwrightWorkerPssKb` | {'int': 4466} |
| `sandHostPssKb` | {'int': 4466} |
| `sessionSyncPssKb` | {'int': 4466} |
| `storeFusePssKb` | {'int': 4466} |
| `supervisorPssKb` | {'int': 4466} |
| `systemdJournaldPssKb` | {'int': 4466} |
| `systemdOtherPssKb` | {'int': 4466} |
| `trustAnchorsPssKb` | {'int': 4466} |
| `uaGovernorPssKb` | {'int': 4466} |
| `unrecognizedNodeProcesses` | {'int': 4466} |
| `unrecognizedNodePssKb` | {'int': 4466} |
| `unrecognizedOtherPssKb` | {'int': 4466} |
| `webBotAuthPssKb` | {'int': 4466} |
| `websockifyPssKb` | {'int': 4466} |
| `windowRouterPssKb` | {'int': 4466} |
| `x11vncPssKb` | {'int': 4466} |
| `xfcePanelPssKb` | {'int': 4466} |
| `xfwm4PssKb` | {'int': 4466} |
| `xvfbPssKb` | {'int': 4466} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 953} |
| `kind` | {'str': 953} |
| `source` | {'str': 953} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4466 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
