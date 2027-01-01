# sandbox_telemetry_parse — 2027-01-01 17:52:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6529901 lines=9330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4212 |
| `process_role_sample` | 4212 |
| `store_fuse_start` | 894 |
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
| `chromeBrowserPssKb` | {'int': 4212} |
| `chromeGpuPssKb` | {'int': 4212} |
| `chromeOtherPssKb` | {'int': 4212} |
| `chromeProcesses` | {'int': 4212} |
| `chromeProfiles` | {'int': 4212} |
| `chromeRendererMaxPssKb` | {'int': 4212} |
| `chromeRendererPssKb` | {'int': 4212} |
| `chromeRenderers` | {'int': 4212} |
| `chromeTabs` | {'int': 4212} |
| `chromeTabsProbedProfiles` | {'int': 4212} |
| `chromeUtilityPssKb` | {'int': 4212} |
| `desktopPssKb` | {'int': 4212} |
| `hostPssKb` | {'int': 4212} |
| `initMode` | {'str': 4212} |
| `kind` | {'str': 4212} |
| `memAvailableKb` | {'int': 4212} |
| `memTotalKb` | {'int': 4212} |
| `memoryTuning` | {'bool': 4212} |
| `otherPssKb` | {'int': 4212} |
| `processes` | {'int': 4212} |
| `pssFallbackProcesses` | {'int': 4212} |
| `pssShmemKb` | {'int': 4212} |
| `shmemKb` | {'int': 4212} |
| `systemdProcesses` | {'int': 4212} |
| `systemdPssKb` | {'int': 4212} |
| `tmpfsDevShmKb` | {'int': 4212} |
| `tmpfsOtherKb` | {'int': 4212} |
| `tmpfsRunKb` | {'int': 4212} |
| `tmpfsRunUserKb` | {'int': 4212} |
| `tmpfsTailnetKb` | {'int': 4212} |
| `tmpfsTotalUsedKb` | {'int': 4212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4212} |
| `boundedLogPssKb` | {'int': 4212} |
| `boxNodeOtherPssKb` | {'int': 4212} |
| `boxSystemPssKb` | {'int': 4212} |
| `cookiePersistPssKb` | {'int': 4212} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4212} |
| `desktopOtherPssKb` | {'int': 4212} |
| `egressTunnelPssKb` | {'int': 4212} |
| `execDaemonPrimaryPssKb` | {'int': 4212} |
| `execDaemonWindowProcesses` | {'int': 4212} |
| `execDaemonWindowPssKb` | {'int': 4212} |
| `exitWatchPssKb` | {'int': 4212} |
| `kind` | {'str': 4212} |
| `memoryTuning` | {'bool': 4212} |
| `memoryWatchPssKb` | {'int': 4212} |
| `picomPssKb` | {'int': 4212} |
| `playwrightServerPssKb` | {'int': 4212} |
| `playwrightWorkerPssKb` | {'int': 4212} |
| `sandHostPssKb` | {'int': 4212} |
| `sessionSyncPssKb` | {'int': 4212} |
| `storeFusePssKb` | {'int': 4212} |
| `supervisorPssKb` | {'int': 4212} |
| `systemdJournaldPssKb` | {'int': 4212} |
| `systemdOtherPssKb` | {'int': 4212} |
| `trustAnchorsPssKb` | {'int': 4212} |
| `uaGovernorPssKb` | {'int': 4212} |
| `unrecognizedNodeProcesses` | {'int': 4212} |
| `unrecognizedNodePssKb` | {'int': 4212} |
| `unrecognizedOtherPssKb` | {'int': 4212} |
| `webBotAuthPssKb` | {'int': 4212} |
| `websockifyPssKb` | {'int': 4212} |
| `windowRouterPssKb` | {'int': 4212} |
| `x11vncPssKb` | {'int': 4212} |
| `xfcePanelPssKb` | {'int': 4212} |
| `xfwm4PssKb` | {'int': 4212} |
| `xvfbPssKb` | {'int': 4212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 894} |
| `kind` | {'str': 894} |
| `source` | {'str': 894} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
