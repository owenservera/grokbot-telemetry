# sandbox_telemetry_parse — 2027-01-01 19:23:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6617037 lines=9459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4268 |
| `process_role_sample` | 4268 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 4268} |
| `chromeGpuPssKb` | {'int': 4268} |
| `chromeOtherPssKb` | {'int': 4268} |
| `chromeProcesses` | {'int': 4268} |
| `chromeProfiles` | {'int': 4268} |
| `chromeRendererMaxPssKb` | {'int': 4268} |
| `chromeRendererPssKb` | {'int': 4268} |
| `chromeRenderers` | {'int': 4268} |
| `chromeTabs` | {'int': 4268} |
| `chromeTabsProbedProfiles` | {'int': 4268} |
| `chromeUtilityPssKb` | {'int': 4268} |
| `desktopPssKb` | {'int': 4268} |
| `hostPssKb` | {'int': 4268} |
| `initMode` | {'str': 4268} |
| `kind` | {'str': 4268} |
| `memAvailableKb` | {'int': 4268} |
| `memTotalKb` | {'int': 4268} |
| `memoryTuning` | {'bool': 4268} |
| `otherPssKb` | {'int': 4268} |
| `processes` | {'int': 4268} |
| `pssFallbackProcesses` | {'int': 4268} |
| `pssShmemKb` | {'int': 4268} |
| `shmemKb` | {'int': 4268} |
| `systemdProcesses` | {'int': 4268} |
| `systemdPssKb` | {'int': 4268} |
| `tmpfsDevShmKb` | {'int': 4268} |
| `tmpfsOtherKb` | {'int': 4268} |
| `tmpfsRunKb` | {'int': 4268} |
| `tmpfsRunUserKb` | {'int': 4268} |
| `tmpfsTailnetKb` | {'int': 4268} |
| `tmpfsTotalUsedKb` | {'int': 4268} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4268} |
| `boundedLogPssKb` | {'int': 4268} |
| `boxNodeOtherPssKb` | {'int': 4268} |
| `boxSystemPssKb` | {'int': 4268} |
| `cookiePersistPssKb` | {'int': 4268} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4268} |
| `desktopOtherPssKb` | {'int': 4268} |
| `egressTunnelPssKb` | {'int': 4268} |
| `execDaemonPrimaryPssKb` | {'int': 4268} |
| `execDaemonWindowProcesses` | {'int': 4268} |
| `execDaemonWindowPssKb` | {'int': 4268} |
| `exitWatchPssKb` | {'int': 4268} |
| `kind` | {'str': 4268} |
| `memoryTuning` | {'bool': 4268} |
| `memoryWatchPssKb` | {'int': 4268} |
| `picomPssKb` | {'int': 4268} |
| `playwrightServerPssKb` | {'int': 4268} |
| `playwrightWorkerPssKb` | {'int': 4268} |
| `sandHostPssKb` | {'int': 4268} |
| `sessionSyncPssKb` | {'int': 4268} |
| `storeFusePssKb` | {'int': 4268} |
| `supervisorPssKb` | {'int': 4268} |
| `systemdJournaldPssKb` | {'int': 4268} |
| `systemdOtherPssKb` | {'int': 4268} |
| `trustAnchorsPssKb` | {'int': 4268} |
| `uaGovernorPssKb` | {'int': 4268} |
| `unrecognizedNodeProcesses` | {'int': 4268} |
| `unrecognizedNodePssKb` | {'int': 4268} |
| `unrecognizedOtherPssKb` | {'int': 4268} |
| `webBotAuthPssKb` | {'int': 4268} |
| `websockifyPssKb` | {'int': 4268} |
| `windowRouterPssKb` | {'int': 4268} |
| `x11vncPssKb` | {'int': 4268} |
| `xfcePanelPssKb` | {'int': 4268} |
| `xfwm4PssKb` | {'int': 4268} |
| `xvfbPssKb` | {'int': 4268} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4268 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
