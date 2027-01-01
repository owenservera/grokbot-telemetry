# sandbox_telemetry_parse — 2027-01-01 21:09:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6736303 lines=9628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4345 |
| `process_role_sample` | 4345 |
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
| `chromeBrowserPssKb` | {'int': 4345} |
| `chromeGpuPssKb` | {'int': 4345} |
| `chromeOtherPssKb` | {'int': 4345} |
| `chromeProcesses` | {'int': 4345} |
| `chromeProfiles` | {'int': 4345} |
| `chromeRendererMaxPssKb` | {'int': 4345} |
| `chromeRendererPssKb` | {'int': 4345} |
| `chromeRenderers` | {'int': 4345} |
| `chromeTabs` | {'int': 4345} |
| `chromeTabsProbedProfiles` | {'int': 4345} |
| `chromeUtilityPssKb` | {'int': 4345} |
| `desktopPssKb` | {'int': 4345} |
| `hostPssKb` | {'int': 4345} |
| `initMode` | {'str': 4345} |
| `kind` | {'str': 4345} |
| `memAvailableKb` | {'int': 4345} |
| `memTotalKb` | {'int': 4345} |
| `memoryTuning` | {'bool': 4345} |
| `otherPssKb` | {'int': 4345} |
| `processes` | {'int': 4345} |
| `pssFallbackProcesses` | {'int': 4345} |
| `pssShmemKb` | {'int': 4345} |
| `shmemKb` | {'int': 4345} |
| `systemdProcesses` | {'int': 4345} |
| `systemdPssKb` | {'int': 4345} |
| `tmpfsDevShmKb` | {'int': 4345} |
| `tmpfsOtherKb` | {'int': 4345} |
| `tmpfsRunKb` | {'int': 4345} |
| `tmpfsRunUserKb` | {'int': 4345} |
| `tmpfsTailnetKb` | {'int': 4345} |
| `tmpfsTotalUsedKb` | {'int': 4345} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4345} |
| `boundedLogPssKb` | {'int': 4345} |
| `boxNodeOtherPssKb` | {'int': 4345} |
| `boxSystemPssKb` | {'int': 4345} |
| `cookiePersistPssKb` | {'int': 4345} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4345} |
| `desktopOtherPssKb` | {'int': 4345} |
| `egressTunnelPssKb` | {'int': 4345} |
| `execDaemonPrimaryPssKb` | {'int': 4345} |
| `execDaemonWindowProcesses` | {'int': 4345} |
| `execDaemonWindowPssKb` | {'int': 4345} |
| `exitWatchPssKb` | {'int': 4345} |
| `kind` | {'str': 4345} |
| `memoryTuning` | {'bool': 4345} |
| `memoryWatchPssKb` | {'int': 4345} |
| `picomPssKb` | {'int': 4345} |
| `playwrightServerPssKb` | {'int': 4345} |
| `playwrightWorkerPssKb` | {'int': 4345} |
| `sandHostPssKb` | {'int': 4345} |
| `sessionSyncPssKb` | {'int': 4345} |
| `storeFusePssKb` | {'int': 4345} |
| `supervisorPssKb` | {'int': 4345} |
| `systemdJournaldPssKb` | {'int': 4345} |
| `systemdOtherPssKb` | {'int': 4345} |
| `trustAnchorsPssKb` | {'int': 4345} |
| `uaGovernorPssKb` | {'int': 4345} |
| `unrecognizedNodeProcesses` | {'int': 4345} |
| `unrecognizedNodePssKb` | {'int': 4345} |
| `unrecognizedOtherPssKb` | {'int': 4345} |
| `webBotAuthPssKb` | {'int': 4345} |
| `websockifyPssKb` | {'int': 4345} |
| `windowRouterPssKb` | {'int': 4345} |
| `x11vncPssKb` | {'int': 4345} |
| `xfcePanelPssKb` | {'int': 4345} |
| `xfwm4PssKb` | {'int': 4345} |
| `xvfbPssKb` | {'int': 4345} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4345 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
