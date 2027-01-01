# sandbox_telemetry_parse — 2027-01-01 15:53:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6399571 lines=9143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4128 |
| `process_role_sample` | 4128 |
| `store_fuse_start` | 875 |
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
| `chromeBrowserPssKb` | {'int': 4128} |
| `chromeGpuPssKb` | {'int': 4128} |
| `chromeOtherPssKb` | {'int': 4128} |
| `chromeProcesses` | {'int': 4128} |
| `chromeProfiles` | {'int': 4128} |
| `chromeRendererMaxPssKb` | {'int': 4128} |
| `chromeRendererPssKb` | {'int': 4128} |
| `chromeRenderers` | {'int': 4128} |
| `chromeTabs` | {'int': 4128} |
| `chromeTabsProbedProfiles` | {'int': 4128} |
| `chromeUtilityPssKb` | {'int': 4128} |
| `desktopPssKb` | {'int': 4128} |
| `hostPssKb` | {'int': 4128} |
| `initMode` | {'str': 4128} |
| `kind` | {'str': 4128} |
| `memAvailableKb` | {'int': 4128} |
| `memTotalKb` | {'int': 4128} |
| `memoryTuning` | {'bool': 4128} |
| `otherPssKb` | {'int': 4128} |
| `processes` | {'int': 4128} |
| `pssFallbackProcesses` | {'int': 4128} |
| `pssShmemKb` | {'int': 4128} |
| `shmemKb` | {'int': 4128} |
| `systemdProcesses` | {'int': 4128} |
| `systemdPssKb` | {'int': 4128} |
| `tmpfsDevShmKb` | {'int': 4128} |
| `tmpfsOtherKb` | {'int': 4128} |
| `tmpfsRunKb` | {'int': 4128} |
| `tmpfsRunUserKb` | {'int': 4128} |
| `tmpfsTailnetKb` | {'int': 4128} |
| `tmpfsTotalUsedKb` | {'int': 4128} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4128} |
| `boundedLogPssKb` | {'int': 4128} |
| `boxNodeOtherPssKb` | {'int': 4128} |
| `boxSystemPssKb` | {'int': 4128} |
| `cookiePersistPssKb` | {'int': 4128} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4128} |
| `desktopOtherPssKb` | {'int': 4128} |
| `egressTunnelPssKb` | {'int': 4128} |
| `execDaemonPrimaryPssKb` | {'int': 4128} |
| `execDaemonWindowProcesses` | {'int': 4128} |
| `execDaemonWindowPssKb` | {'int': 4128} |
| `exitWatchPssKb` | {'int': 4128} |
| `kind` | {'str': 4128} |
| `memoryTuning` | {'bool': 4128} |
| `memoryWatchPssKb` | {'int': 4128} |
| `picomPssKb` | {'int': 4128} |
| `playwrightServerPssKb` | {'int': 4128} |
| `playwrightWorkerPssKb` | {'int': 4128} |
| `sandHostPssKb` | {'int': 4128} |
| `sessionSyncPssKb` | {'int': 4128} |
| `storeFusePssKb` | {'int': 4128} |
| `supervisorPssKb` | {'int': 4128} |
| `systemdJournaldPssKb` | {'int': 4128} |
| `systemdOtherPssKb` | {'int': 4128} |
| `trustAnchorsPssKb` | {'int': 4128} |
| `uaGovernorPssKb` | {'int': 4128} |
| `unrecognizedNodeProcesses` | {'int': 4128} |
| `unrecognizedNodePssKb` | {'int': 4128} |
| `unrecognizedOtherPssKb` | {'int': 4128} |
| `webBotAuthPssKb` | {'int': 4128} |
| `websockifyPssKb` | {'int': 4128} |
| `windowRouterPssKb` | {'int': 4128} |
| `x11vncPssKb` | {'int': 4128} |
| `xfcePanelPssKb` | {'int': 4128} |
| `xfwm4PssKb` | {'int': 4128} |
| `xvfbPssKb` | {'int': 4128} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 875} |
| `kind` | {'str': 875} |
| `source` | {'str': 875} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4128 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
