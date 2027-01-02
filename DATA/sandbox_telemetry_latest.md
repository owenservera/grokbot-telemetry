# sandbox_telemetry_parse — 2027-01-02 14:59:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7889834 lines=11275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5089 |
| `process_role_sample` | 5089 |
| `store_fuse_start` | 1085 |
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
| `chromeBrowserPssKb` | {'int': 5089} |
| `chromeGpuPssKb` | {'int': 5089} |
| `chromeOtherPssKb` | {'int': 5089} |
| `chromeProcesses` | {'int': 5089} |
| `chromeProfiles` | {'int': 5089} |
| `chromeRendererMaxPssKb` | {'int': 5089} |
| `chromeRendererPssKb` | {'int': 5089} |
| `chromeRenderers` | {'int': 5089} |
| `chromeTabs` | {'int': 5089} |
| `chromeTabsProbedProfiles` | {'int': 5089} |
| `chromeUtilityPssKb` | {'int': 5089} |
| `desktopPssKb` | {'int': 5089} |
| `hostPssKb` | {'int': 5089} |
| `initMode` | {'str': 5089} |
| `kind` | {'str': 5089} |
| `memAvailableKb` | {'int': 5089} |
| `memTotalKb` | {'int': 5089} |
| `memoryTuning` | {'bool': 5089} |
| `otherPssKb` | {'int': 5089} |
| `processes` | {'int': 5089} |
| `pssFallbackProcesses` | {'int': 5089} |
| `pssShmemKb` | {'int': 5089} |
| `shmemKb` | {'int': 5089} |
| `systemdProcesses` | {'int': 5089} |
| `systemdPssKb` | {'int': 5089} |
| `tmpfsDevShmKb` | {'int': 5089} |
| `tmpfsOtherKb` | {'int': 5089} |
| `tmpfsRunKb` | {'int': 5089} |
| `tmpfsRunUserKb` | {'int': 5089} |
| `tmpfsTailnetKb` | {'int': 5089} |
| `tmpfsTotalUsedKb` | {'int': 5089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5089} |
| `boundedLogPssKb` | {'int': 5089} |
| `boxNodeOtherPssKb` | {'int': 5089} |
| `boxSystemPssKb` | {'int': 5089} |
| `cookiePersistPssKb` | {'int': 5089} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5089} |
| `desktopOtherPssKb` | {'int': 5089} |
| `egressTunnelPssKb` | {'int': 5089} |
| `execDaemonPrimaryPssKb` | {'int': 5089} |
| `execDaemonWindowProcesses` | {'int': 5089} |
| `execDaemonWindowPssKb` | {'int': 5089} |
| `exitWatchPssKb` | {'int': 5089} |
| `kind` | {'str': 5089} |
| `memoryTuning` | {'bool': 5089} |
| `memoryWatchPssKb` | {'int': 5089} |
| `picomPssKb` | {'int': 5089} |
| `playwrightServerPssKb` | {'int': 5089} |
| `playwrightWorkerPssKb` | {'int': 5089} |
| `sandHostPssKb` | {'int': 5089} |
| `sessionSyncPssKb` | {'int': 5089} |
| `storeFusePssKb` | {'int': 5089} |
| `supervisorPssKb` | {'int': 5089} |
| `systemdJournaldPssKb` | {'int': 5089} |
| `systemdOtherPssKb` | {'int': 5089} |
| `trustAnchorsPssKb` | {'int': 5089} |
| `uaGovernorPssKb` | {'int': 5089} |
| `unrecognizedNodeProcesses` | {'int': 5089} |
| `unrecognizedNodePssKb` | {'int': 5089} |
| `unrecognizedOtherPssKb` | {'int': 5089} |
| `webBotAuthPssKb` | {'int': 5089} |
| `websockifyPssKb` | {'int': 5089} |
| `windowRouterPssKb` | {'int': 5089} |
| `x11vncPssKb` | {'int': 5089} |
| `xfcePanelPssKb` | {'int': 5089} |
| `xfwm4PssKb` | {'int': 5089} |
| `xvfbPssKb` | {'int': 5089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1085} |
| `kind` | {'str': 1085} |
| `source` | {'str': 1085} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
