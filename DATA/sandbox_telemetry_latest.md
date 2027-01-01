# sandbox_telemetry_parse — 2027-01-01 18:19:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6556414 lines=9370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4229 |
| `process_role_sample` | 4229 |
| `store_fuse_start` | 900 |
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
| `chromeBrowserPssKb` | {'int': 4229} |
| `chromeGpuPssKb` | {'int': 4229} |
| `chromeOtherPssKb` | {'int': 4229} |
| `chromeProcesses` | {'int': 4229} |
| `chromeProfiles` | {'int': 4229} |
| `chromeRendererMaxPssKb` | {'int': 4229} |
| `chromeRendererPssKb` | {'int': 4229} |
| `chromeRenderers` | {'int': 4229} |
| `chromeTabs` | {'int': 4229} |
| `chromeTabsProbedProfiles` | {'int': 4229} |
| `chromeUtilityPssKb` | {'int': 4229} |
| `desktopPssKb` | {'int': 4229} |
| `hostPssKb` | {'int': 4229} |
| `initMode` | {'str': 4229} |
| `kind` | {'str': 4229} |
| `memAvailableKb` | {'int': 4229} |
| `memTotalKb` | {'int': 4229} |
| `memoryTuning` | {'bool': 4229} |
| `otherPssKb` | {'int': 4229} |
| `processes` | {'int': 4229} |
| `pssFallbackProcesses` | {'int': 4229} |
| `pssShmemKb` | {'int': 4229} |
| `shmemKb` | {'int': 4229} |
| `systemdProcesses` | {'int': 4229} |
| `systemdPssKb` | {'int': 4229} |
| `tmpfsDevShmKb` | {'int': 4229} |
| `tmpfsOtherKb` | {'int': 4229} |
| `tmpfsRunKb` | {'int': 4229} |
| `tmpfsRunUserKb` | {'int': 4229} |
| `tmpfsTailnetKb` | {'int': 4229} |
| `tmpfsTotalUsedKb` | {'int': 4229} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4229} |
| `boundedLogPssKb` | {'int': 4229} |
| `boxNodeOtherPssKb` | {'int': 4229} |
| `boxSystemPssKb` | {'int': 4229} |
| `cookiePersistPssKb` | {'int': 4229} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4229} |
| `desktopOtherPssKb` | {'int': 4229} |
| `egressTunnelPssKb` | {'int': 4229} |
| `execDaemonPrimaryPssKb` | {'int': 4229} |
| `execDaemonWindowProcesses` | {'int': 4229} |
| `execDaemonWindowPssKb` | {'int': 4229} |
| `exitWatchPssKb` | {'int': 4229} |
| `kind` | {'str': 4229} |
| `memoryTuning` | {'bool': 4229} |
| `memoryWatchPssKb` | {'int': 4229} |
| `picomPssKb` | {'int': 4229} |
| `playwrightServerPssKb` | {'int': 4229} |
| `playwrightWorkerPssKb` | {'int': 4229} |
| `sandHostPssKb` | {'int': 4229} |
| `sessionSyncPssKb` | {'int': 4229} |
| `storeFusePssKb` | {'int': 4229} |
| `supervisorPssKb` | {'int': 4229} |
| `systemdJournaldPssKb` | {'int': 4229} |
| `systemdOtherPssKb` | {'int': 4229} |
| `trustAnchorsPssKb` | {'int': 4229} |
| `uaGovernorPssKb` | {'int': 4229} |
| `unrecognizedNodeProcesses` | {'int': 4229} |
| `unrecognizedNodePssKb` | {'int': 4229} |
| `unrecognizedOtherPssKb` | {'int': 4229} |
| `webBotAuthPssKb` | {'int': 4229} |
| `websockifyPssKb` | {'int': 4229} |
| `windowRouterPssKb` | {'int': 4229} |
| `x11vncPssKb` | {'int': 4229} |
| `xfcePanelPssKb` | {'int': 4229} |
| `xfwm4PssKb` | {'int': 4229} |
| `xvfbPssKb` | {'int': 4229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 900} |
| `kind` | {'str': 900} |
| `source` | {'str': 900} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4229 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
