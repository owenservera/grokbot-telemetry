# sandbox_telemetry_parse — 2027-01-01 19:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6629404 lines=9476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4276 |
| `process_role_sample` | 4276 |
| `store_fuse_start` | 912 |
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
| `chromeBrowserPssKb` | {'int': 4276} |
| `chromeGpuPssKb` | {'int': 4276} |
| `chromeOtherPssKb` | {'int': 4276} |
| `chromeProcesses` | {'int': 4276} |
| `chromeProfiles` | {'int': 4276} |
| `chromeRendererMaxPssKb` | {'int': 4276} |
| `chromeRendererPssKb` | {'int': 4276} |
| `chromeRenderers` | {'int': 4276} |
| `chromeTabs` | {'int': 4276} |
| `chromeTabsProbedProfiles` | {'int': 4276} |
| `chromeUtilityPssKb` | {'int': 4276} |
| `desktopPssKb` | {'int': 4276} |
| `hostPssKb` | {'int': 4276} |
| `initMode` | {'str': 4276} |
| `kind` | {'str': 4276} |
| `memAvailableKb` | {'int': 4276} |
| `memTotalKb` | {'int': 4276} |
| `memoryTuning` | {'bool': 4276} |
| `otherPssKb` | {'int': 4276} |
| `processes` | {'int': 4276} |
| `pssFallbackProcesses` | {'int': 4276} |
| `pssShmemKb` | {'int': 4276} |
| `shmemKb` | {'int': 4276} |
| `systemdProcesses` | {'int': 4276} |
| `systemdPssKb` | {'int': 4276} |
| `tmpfsDevShmKb` | {'int': 4276} |
| `tmpfsOtherKb` | {'int': 4276} |
| `tmpfsRunKb` | {'int': 4276} |
| `tmpfsRunUserKb` | {'int': 4276} |
| `tmpfsTailnetKb` | {'int': 4276} |
| `tmpfsTotalUsedKb` | {'int': 4276} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4276} |
| `boundedLogPssKb` | {'int': 4276} |
| `boxNodeOtherPssKb` | {'int': 4276} |
| `boxSystemPssKb` | {'int': 4276} |
| `cookiePersistPssKb` | {'int': 4276} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4276} |
| `desktopOtherPssKb` | {'int': 4276} |
| `egressTunnelPssKb` | {'int': 4276} |
| `execDaemonPrimaryPssKb` | {'int': 4276} |
| `execDaemonWindowProcesses` | {'int': 4276} |
| `execDaemonWindowPssKb` | {'int': 4276} |
| `exitWatchPssKb` | {'int': 4276} |
| `kind` | {'str': 4276} |
| `memoryTuning` | {'bool': 4276} |
| `memoryWatchPssKb` | {'int': 4276} |
| `picomPssKb` | {'int': 4276} |
| `playwrightServerPssKb` | {'int': 4276} |
| `playwrightWorkerPssKb` | {'int': 4276} |
| `sandHostPssKb` | {'int': 4276} |
| `sessionSyncPssKb` | {'int': 4276} |
| `storeFusePssKb` | {'int': 4276} |
| `supervisorPssKb` | {'int': 4276} |
| `systemdJournaldPssKb` | {'int': 4276} |
| `systemdOtherPssKb` | {'int': 4276} |
| `trustAnchorsPssKb` | {'int': 4276} |
| `uaGovernorPssKb` | {'int': 4276} |
| `unrecognizedNodeProcesses` | {'int': 4276} |
| `unrecognizedNodePssKb` | {'int': 4276} |
| `unrecognizedOtherPssKb` | {'int': 4276} |
| `webBotAuthPssKb` | {'int': 4276} |
| `websockifyPssKb` | {'int': 4276} |
| `windowRouterPssKb` | {'int': 4276} |
| `x11vncPssKb` | {'int': 4276} |
| `xfcePanelPssKb` | {'int': 4276} |
| `xfwm4PssKb` | {'int': 4276} |
| `xvfbPssKb` | {'int': 4276} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 912} |
| `kind` | {'str': 912} |
| `source` | {'str': 912} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4276 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
