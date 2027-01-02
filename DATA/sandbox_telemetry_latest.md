# sandbox_telemetry_parse — 2027-01-02 15:52:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7953084 lines=11361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5130 |
| `process_role_sample` | 5130 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 5130} |
| `chromeGpuPssKb` | {'int': 5130} |
| `chromeOtherPssKb` | {'int': 5130} |
| `chromeProcesses` | {'int': 5130} |
| `chromeProfiles` | {'int': 5130} |
| `chromeRendererMaxPssKb` | {'int': 5130} |
| `chromeRendererPssKb` | {'int': 5130} |
| `chromeRenderers` | {'int': 5130} |
| `chromeTabs` | {'int': 5130} |
| `chromeTabsProbedProfiles` | {'int': 5130} |
| `chromeUtilityPssKb` | {'int': 5130} |
| `desktopPssKb` | {'int': 5130} |
| `hostPssKb` | {'int': 5130} |
| `initMode` | {'str': 5130} |
| `kind` | {'str': 5130} |
| `memAvailableKb` | {'int': 5130} |
| `memTotalKb` | {'int': 5130} |
| `memoryTuning` | {'bool': 5130} |
| `otherPssKb` | {'int': 5130} |
| `processes` | {'int': 5130} |
| `pssFallbackProcesses` | {'int': 5130} |
| `pssShmemKb` | {'int': 5130} |
| `shmemKb` | {'int': 5130} |
| `systemdProcesses` | {'int': 5130} |
| `systemdPssKb` | {'int': 5130} |
| `tmpfsDevShmKb` | {'int': 5130} |
| `tmpfsOtherKb` | {'int': 5130} |
| `tmpfsRunKb` | {'int': 5130} |
| `tmpfsRunUserKb` | {'int': 5130} |
| `tmpfsTailnetKb` | {'int': 5130} |
| `tmpfsTotalUsedKb` | {'int': 5130} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5130} |
| `boundedLogPssKb` | {'int': 5130} |
| `boxNodeOtherPssKb` | {'int': 5130} |
| `boxSystemPssKb` | {'int': 5130} |
| `cookiePersistPssKb` | {'int': 5130} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5130} |
| `desktopOtherPssKb` | {'int': 5130} |
| `egressTunnelPssKb` | {'int': 5130} |
| `execDaemonPrimaryPssKb` | {'int': 5130} |
| `execDaemonWindowProcesses` | {'int': 5130} |
| `execDaemonWindowPssKb` | {'int': 5130} |
| `exitWatchPssKb` | {'int': 5130} |
| `kind` | {'str': 5130} |
| `memoryTuning` | {'bool': 5130} |
| `memoryWatchPssKb` | {'int': 5130} |
| `picomPssKb` | {'int': 5130} |
| `playwrightServerPssKb` | {'int': 5130} |
| `playwrightWorkerPssKb` | {'int': 5130} |
| `sandHostPssKb` | {'int': 5130} |
| `sessionSyncPssKb` | {'int': 5130} |
| `storeFusePssKb` | {'int': 5130} |
| `supervisorPssKb` | {'int': 5130} |
| `systemdJournaldPssKb` | {'int': 5130} |
| `systemdOtherPssKb` | {'int': 5130} |
| `trustAnchorsPssKb` | {'int': 5130} |
| `uaGovernorPssKb` | {'int': 5130} |
| `unrecognizedNodeProcesses` | {'int': 5130} |
| `unrecognizedNodePssKb` | {'int': 5130} |
| `unrecognizedOtherPssKb` | {'int': 5130} |
| `webBotAuthPssKb` | {'int': 5130} |
| `websockifyPssKb` | {'int': 5130} |
| `windowRouterPssKb` | {'int': 5130} |
| `x11vncPssKb` | {'int': 5130} |
| `xfcePanelPssKb` | {'int': 5130} |
| `xfwm4PssKb` | {'int': 5130} |
| `xvfbPssKb` | {'int': 5130} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5130 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
