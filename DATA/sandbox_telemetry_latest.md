# sandbox_telemetry_parse — 2027-01-01 14:29:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6305164 lines=9010
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4067 |
| `process_role_sample` | 4067 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 4067} |
| `chromeGpuPssKb` | {'int': 4067} |
| `chromeOtherPssKb` | {'int': 4067} |
| `chromeProcesses` | {'int': 4067} |
| `chromeProfiles` | {'int': 4067} |
| `chromeRendererMaxPssKb` | {'int': 4067} |
| `chromeRendererPssKb` | {'int': 4067} |
| `chromeRenderers` | {'int': 4067} |
| `chromeTabs` | {'int': 4067} |
| `chromeTabsProbedProfiles` | {'int': 4067} |
| `chromeUtilityPssKb` | {'int': 4067} |
| `desktopPssKb` | {'int': 4067} |
| `hostPssKb` | {'int': 4067} |
| `initMode` | {'str': 4067} |
| `kind` | {'str': 4067} |
| `memAvailableKb` | {'int': 4067} |
| `memTotalKb` | {'int': 4067} |
| `memoryTuning` | {'bool': 4067} |
| `otherPssKb` | {'int': 4067} |
| `processes` | {'int': 4067} |
| `pssFallbackProcesses` | {'int': 4067} |
| `pssShmemKb` | {'int': 4067} |
| `shmemKb` | {'int': 4067} |
| `systemdProcesses` | {'int': 4067} |
| `systemdPssKb` | {'int': 4067} |
| `tmpfsDevShmKb` | {'int': 4067} |
| `tmpfsOtherKb` | {'int': 4067} |
| `tmpfsRunKb` | {'int': 4067} |
| `tmpfsRunUserKb` | {'int': 4067} |
| `tmpfsTailnetKb` | {'int': 4067} |
| `tmpfsTotalUsedKb` | {'int': 4067} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4067} |
| `boundedLogPssKb` | {'int': 4067} |
| `boxNodeOtherPssKb` | {'int': 4067} |
| `boxSystemPssKb` | {'int': 4067} |
| `cookiePersistPssKb` | {'int': 4067} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4067} |
| `desktopOtherPssKb` | {'int': 4067} |
| `egressTunnelPssKb` | {'int': 4067} |
| `execDaemonPrimaryPssKb` | {'int': 4067} |
| `execDaemonWindowProcesses` | {'int': 4067} |
| `execDaemonWindowPssKb` | {'int': 4067} |
| `exitWatchPssKb` | {'int': 4067} |
| `kind` | {'str': 4067} |
| `memoryTuning` | {'bool': 4067} |
| `memoryWatchPssKb` | {'int': 4067} |
| `picomPssKb` | {'int': 4067} |
| `playwrightServerPssKb` | {'int': 4067} |
| `playwrightWorkerPssKb` | {'int': 4067} |
| `sandHostPssKb` | {'int': 4067} |
| `sessionSyncPssKb` | {'int': 4067} |
| `storeFusePssKb` | {'int': 4067} |
| `supervisorPssKb` | {'int': 4067} |
| `systemdJournaldPssKb` | {'int': 4067} |
| `systemdOtherPssKb` | {'int': 4067} |
| `trustAnchorsPssKb` | {'int': 4067} |
| `uaGovernorPssKb` | {'int': 4067} |
| `unrecognizedNodeProcesses` | {'int': 4067} |
| `unrecognizedNodePssKb` | {'int': 4067} |
| `unrecognizedOtherPssKb` | {'int': 4067} |
| `webBotAuthPssKb` | {'int': 4067} |
| `websockifyPssKb` | {'int': 4067} |
| `windowRouterPssKb` | {'int': 4067} |
| `x11vncPssKb` | {'int': 4067} |
| `xfcePanelPssKb` | {'int': 4067} |
| `xfwm4PssKb` | {'int': 4067} |
| `xvfbPssKb` | {'int': 4067} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4067 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
