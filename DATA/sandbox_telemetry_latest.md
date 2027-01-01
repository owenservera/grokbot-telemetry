# sandbox_telemetry_parse — 2027-01-02 00:44:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6961031 lines=9948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4490 |
| `process_role_sample` | 4490 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4490} |
| `chromeGpuPssKb` | {'int': 4490} |
| `chromeOtherPssKb` | {'int': 4490} |
| `chromeProcesses` | {'int': 4490} |
| `chromeProfiles` | {'int': 4490} |
| `chromeRendererMaxPssKb` | {'int': 4490} |
| `chromeRendererPssKb` | {'int': 4490} |
| `chromeRenderers` | {'int': 4490} |
| `chromeTabs` | {'int': 4490} |
| `chromeTabsProbedProfiles` | {'int': 4490} |
| `chromeUtilityPssKb` | {'int': 4490} |
| `desktopPssKb` | {'int': 4490} |
| `hostPssKb` | {'int': 4490} |
| `initMode` | {'str': 4490} |
| `kind` | {'str': 4490} |
| `memAvailableKb` | {'int': 4490} |
| `memTotalKb` | {'int': 4490} |
| `memoryTuning` | {'bool': 4490} |
| `otherPssKb` | {'int': 4490} |
| `processes` | {'int': 4490} |
| `pssFallbackProcesses` | {'int': 4490} |
| `pssShmemKb` | {'int': 4490} |
| `shmemKb` | {'int': 4490} |
| `systemdProcesses` | {'int': 4490} |
| `systemdPssKb` | {'int': 4490} |
| `tmpfsDevShmKb` | {'int': 4490} |
| `tmpfsOtherKb` | {'int': 4490} |
| `tmpfsRunKb` | {'int': 4490} |
| `tmpfsRunUserKb` | {'int': 4490} |
| `tmpfsTailnetKb` | {'int': 4490} |
| `tmpfsTotalUsedKb` | {'int': 4490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4490} |
| `boundedLogPssKb` | {'int': 4490} |
| `boxNodeOtherPssKb` | {'int': 4490} |
| `boxSystemPssKb` | {'int': 4490} |
| `cookiePersistPssKb` | {'int': 4490} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4490} |
| `desktopOtherPssKb` | {'int': 4490} |
| `egressTunnelPssKb` | {'int': 4490} |
| `execDaemonPrimaryPssKb` | {'int': 4490} |
| `execDaemonWindowProcesses` | {'int': 4490} |
| `execDaemonWindowPssKb` | {'int': 4490} |
| `exitWatchPssKb` | {'int': 4490} |
| `kind` | {'str': 4490} |
| `memoryTuning` | {'bool': 4490} |
| `memoryWatchPssKb` | {'int': 4490} |
| `picomPssKb` | {'int': 4490} |
| `playwrightServerPssKb` | {'int': 4490} |
| `playwrightWorkerPssKb` | {'int': 4490} |
| `sandHostPssKb` | {'int': 4490} |
| `sessionSyncPssKb` | {'int': 4490} |
| `storeFusePssKb` | {'int': 4490} |
| `supervisorPssKb` | {'int': 4490} |
| `systemdJournaldPssKb` | {'int': 4490} |
| `systemdOtherPssKb` | {'int': 4490} |
| `trustAnchorsPssKb` | {'int': 4490} |
| `uaGovernorPssKb` | {'int': 4490} |
| `unrecognizedNodeProcesses` | {'int': 4490} |
| `unrecognizedNodePssKb` | {'int': 4490} |
| `unrecognizedOtherPssKb` | {'int': 4490} |
| `webBotAuthPssKb` | {'int': 4490} |
| `websockifyPssKb` | {'int': 4490} |
| `windowRouterPssKb` | {'int': 4490} |
| `x11vncPssKb` | {'int': 4490} |
| `xfcePanelPssKb` | {'int': 4490} |
| `xfwm4PssKb` | {'int': 4490} |
| `xvfbPssKb` | {'int': 4490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
