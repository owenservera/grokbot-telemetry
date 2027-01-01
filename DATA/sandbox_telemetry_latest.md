# sandbox_telemetry_parse — 2027-01-01 20:59:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6720963 lines=9608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4335 |
| `process_role_sample` | 4335 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4335} |
| `chromeGpuPssKb` | {'int': 4335} |
| `chromeOtherPssKb` | {'int': 4335} |
| `chromeProcesses` | {'int': 4335} |
| `chromeProfiles` | {'int': 4335} |
| `chromeRendererMaxPssKb` | {'int': 4335} |
| `chromeRendererPssKb` | {'int': 4335} |
| `chromeRenderers` | {'int': 4335} |
| `chromeTabs` | {'int': 4335} |
| `chromeTabsProbedProfiles` | {'int': 4335} |
| `chromeUtilityPssKb` | {'int': 4335} |
| `desktopPssKb` | {'int': 4335} |
| `hostPssKb` | {'int': 4335} |
| `initMode` | {'str': 4335} |
| `kind` | {'str': 4335} |
| `memAvailableKb` | {'int': 4335} |
| `memTotalKb` | {'int': 4335} |
| `memoryTuning` | {'bool': 4335} |
| `otherPssKb` | {'int': 4335} |
| `processes` | {'int': 4335} |
| `pssFallbackProcesses` | {'int': 4335} |
| `pssShmemKb` | {'int': 4335} |
| `shmemKb` | {'int': 4335} |
| `systemdProcesses` | {'int': 4335} |
| `systemdPssKb` | {'int': 4335} |
| `tmpfsDevShmKb` | {'int': 4335} |
| `tmpfsOtherKb` | {'int': 4335} |
| `tmpfsRunKb` | {'int': 4335} |
| `tmpfsRunUserKb` | {'int': 4335} |
| `tmpfsTailnetKb` | {'int': 4335} |
| `tmpfsTotalUsedKb` | {'int': 4335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4335} |
| `boundedLogPssKb` | {'int': 4335} |
| `boxNodeOtherPssKb` | {'int': 4335} |
| `boxSystemPssKb` | {'int': 4335} |
| `cookiePersistPssKb` | {'int': 4335} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4335} |
| `desktopOtherPssKb` | {'int': 4335} |
| `egressTunnelPssKb` | {'int': 4335} |
| `execDaemonPrimaryPssKb` | {'int': 4335} |
| `execDaemonWindowProcesses` | {'int': 4335} |
| `execDaemonWindowPssKb` | {'int': 4335} |
| `exitWatchPssKb` | {'int': 4335} |
| `kind` | {'str': 4335} |
| `memoryTuning` | {'bool': 4335} |
| `memoryWatchPssKb` | {'int': 4335} |
| `picomPssKb` | {'int': 4335} |
| `playwrightServerPssKb` | {'int': 4335} |
| `playwrightWorkerPssKb` | {'int': 4335} |
| `sandHostPssKb` | {'int': 4335} |
| `sessionSyncPssKb` | {'int': 4335} |
| `storeFusePssKb` | {'int': 4335} |
| `supervisorPssKb` | {'int': 4335} |
| `systemdJournaldPssKb` | {'int': 4335} |
| `systemdOtherPssKb` | {'int': 4335} |
| `trustAnchorsPssKb` | {'int': 4335} |
| `uaGovernorPssKb` | {'int': 4335} |
| `unrecognizedNodeProcesses` | {'int': 4335} |
| `unrecognizedNodePssKb` | {'int': 4335} |
| `unrecognizedOtherPssKb` | {'int': 4335} |
| `webBotAuthPssKb` | {'int': 4335} |
| `websockifyPssKb` | {'int': 4335} |
| `windowRouterPssKb` | {'int': 4335} |
| `x11vncPssKb` | {'int': 4335} |
| `xfcePanelPssKb` | {'int': 4335} |
| `xfwm4PssKb` | {'int': 4335} |
| `xvfbPssKb` | {'int': 4335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
