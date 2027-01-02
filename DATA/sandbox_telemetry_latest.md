# sandbox_telemetry_parse — 2027-01-02 11:36:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7683156 lines=10975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4956 |
| `process_role_sample` | 4956 |
| `store_fuse_start` | 1051 |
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
| `chromeBrowserPssKb` | {'int': 4956} |
| `chromeGpuPssKb` | {'int': 4956} |
| `chromeOtherPssKb` | {'int': 4956} |
| `chromeProcesses` | {'int': 4956} |
| `chromeProfiles` | {'int': 4956} |
| `chromeRendererMaxPssKb` | {'int': 4956} |
| `chromeRendererPssKb` | {'int': 4956} |
| `chromeRenderers` | {'int': 4956} |
| `chromeTabs` | {'int': 4956} |
| `chromeTabsProbedProfiles` | {'int': 4956} |
| `chromeUtilityPssKb` | {'int': 4956} |
| `desktopPssKb` | {'int': 4956} |
| `hostPssKb` | {'int': 4956} |
| `initMode` | {'str': 4956} |
| `kind` | {'str': 4956} |
| `memAvailableKb` | {'int': 4956} |
| `memTotalKb` | {'int': 4956} |
| `memoryTuning` | {'bool': 4956} |
| `otherPssKb` | {'int': 4956} |
| `processes` | {'int': 4956} |
| `pssFallbackProcesses` | {'int': 4956} |
| `pssShmemKb` | {'int': 4956} |
| `shmemKb` | {'int': 4956} |
| `systemdProcesses` | {'int': 4956} |
| `systemdPssKb` | {'int': 4956} |
| `tmpfsDevShmKb` | {'int': 4956} |
| `tmpfsOtherKb` | {'int': 4956} |
| `tmpfsRunKb` | {'int': 4956} |
| `tmpfsRunUserKb` | {'int': 4956} |
| `tmpfsTailnetKb` | {'int': 4956} |
| `tmpfsTotalUsedKb` | {'int': 4956} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4956} |
| `boundedLogPssKb` | {'int': 4956} |
| `boxNodeOtherPssKb` | {'int': 4956} |
| `boxSystemPssKb` | {'int': 4956} |
| `cookiePersistPssKb` | {'int': 4956} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4956} |
| `desktopOtherPssKb` | {'int': 4956} |
| `egressTunnelPssKb` | {'int': 4956} |
| `execDaemonPrimaryPssKb` | {'int': 4956} |
| `execDaemonWindowProcesses` | {'int': 4956} |
| `execDaemonWindowPssKb` | {'int': 4956} |
| `exitWatchPssKb` | {'int': 4956} |
| `kind` | {'str': 4956} |
| `memoryTuning` | {'bool': 4956} |
| `memoryWatchPssKb` | {'int': 4956} |
| `picomPssKb` | {'int': 4956} |
| `playwrightServerPssKb` | {'int': 4956} |
| `playwrightWorkerPssKb` | {'int': 4956} |
| `sandHostPssKb` | {'int': 4956} |
| `sessionSyncPssKb` | {'int': 4956} |
| `storeFusePssKb` | {'int': 4956} |
| `supervisorPssKb` | {'int': 4956} |
| `systemdJournaldPssKb` | {'int': 4956} |
| `systemdOtherPssKb` | {'int': 4956} |
| `trustAnchorsPssKb` | {'int': 4956} |
| `uaGovernorPssKb` | {'int': 4956} |
| `unrecognizedNodeProcesses` | {'int': 4956} |
| `unrecognizedNodePssKb` | {'int': 4956} |
| `unrecognizedOtherPssKb` | {'int': 4956} |
| `webBotAuthPssKb` | {'int': 4956} |
| `websockifyPssKb` | {'int': 4956} |
| `windowRouterPssKb` | {'int': 4956} |
| `x11vncPssKb` | {'int': 4956} |
| `xfcePanelPssKb` | {'int': 4956} |
| `xfwm4PssKb` | {'int': 4956} |
| `xvfbPssKb` | {'int': 4956} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1051} |
| `kind` | {'str': 1051} |
| `source` | {'str': 1051} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4956 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
