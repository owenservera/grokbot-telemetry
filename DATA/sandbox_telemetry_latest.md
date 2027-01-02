# sandbox_telemetry_parse — 2027-01-02 11:13:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7658295 lines=10939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4940 |
| `process_role_sample` | 4940 |
| `store_fuse_start` | 1047 |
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
| `chromeBrowserPssKb` | {'int': 4940} |
| `chromeGpuPssKb` | {'int': 4940} |
| `chromeOtherPssKb` | {'int': 4940} |
| `chromeProcesses` | {'int': 4940} |
| `chromeProfiles` | {'int': 4940} |
| `chromeRendererMaxPssKb` | {'int': 4940} |
| `chromeRendererPssKb` | {'int': 4940} |
| `chromeRenderers` | {'int': 4940} |
| `chromeTabs` | {'int': 4940} |
| `chromeTabsProbedProfiles` | {'int': 4940} |
| `chromeUtilityPssKb` | {'int': 4940} |
| `desktopPssKb` | {'int': 4940} |
| `hostPssKb` | {'int': 4940} |
| `initMode` | {'str': 4940} |
| `kind` | {'str': 4940} |
| `memAvailableKb` | {'int': 4940} |
| `memTotalKb` | {'int': 4940} |
| `memoryTuning` | {'bool': 4940} |
| `otherPssKb` | {'int': 4940} |
| `processes` | {'int': 4940} |
| `pssFallbackProcesses` | {'int': 4940} |
| `pssShmemKb` | {'int': 4940} |
| `shmemKb` | {'int': 4940} |
| `systemdProcesses` | {'int': 4940} |
| `systemdPssKb` | {'int': 4940} |
| `tmpfsDevShmKb` | {'int': 4940} |
| `tmpfsOtherKb` | {'int': 4940} |
| `tmpfsRunKb` | {'int': 4940} |
| `tmpfsRunUserKb` | {'int': 4940} |
| `tmpfsTailnetKb` | {'int': 4940} |
| `tmpfsTotalUsedKb` | {'int': 4940} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4940} |
| `boundedLogPssKb` | {'int': 4940} |
| `boxNodeOtherPssKb` | {'int': 4940} |
| `boxSystemPssKb` | {'int': 4940} |
| `cookiePersistPssKb` | {'int': 4940} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4940} |
| `desktopOtherPssKb` | {'int': 4940} |
| `egressTunnelPssKb` | {'int': 4940} |
| `execDaemonPrimaryPssKb` | {'int': 4940} |
| `execDaemonWindowProcesses` | {'int': 4940} |
| `execDaemonWindowPssKb` | {'int': 4940} |
| `exitWatchPssKb` | {'int': 4940} |
| `kind` | {'str': 4940} |
| `memoryTuning` | {'bool': 4940} |
| `memoryWatchPssKb` | {'int': 4940} |
| `picomPssKb` | {'int': 4940} |
| `playwrightServerPssKb` | {'int': 4940} |
| `playwrightWorkerPssKb` | {'int': 4940} |
| `sandHostPssKb` | {'int': 4940} |
| `sessionSyncPssKb` | {'int': 4940} |
| `storeFusePssKb` | {'int': 4940} |
| `supervisorPssKb` | {'int': 4940} |
| `systemdJournaldPssKb` | {'int': 4940} |
| `systemdOtherPssKb` | {'int': 4940} |
| `trustAnchorsPssKb` | {'int': 4940} |
| `uaGovernorPssKb` | {'int': 4940} |
| `unrecognizedNodeProcesses` | {'int': 4940} |
| `unrecognizedNodePssKb` | {'int': 4940} |
| `unrecognizedOtherPssKb` | {'int': 4940} |
| `webBotAuthPssKb` | {'int': 4940} |
| `websockifyPssKb` | {'int': 4940} |
| `windowRouterPssKb` | {'int': 4940} |
| `x11vncPssKb` | {'int': 4940} |
| `xfcePanelPssKb` | {'int': 4940} |
| `xfwm4PssKb` | {'int': 4940} |
| `xvfbPssKb` | {'int': 4940} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1047} |
| `kind` | {'str': 1047} |
| `source` | {'str': 1047} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4940 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
