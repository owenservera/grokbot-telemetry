# sandbox_telemetry_parse — 2027-01-01 19:38:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6637078 lines=9486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4281 |
| `process_role_sample` | 4281 |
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
| `chromeBrowserPssKb` | {'int': 4281} |
| `chromeGpuPssKb` | {'int': 4281} |
| `chromeOtherPssKb` | {'int': 4281} |
| `chromeProcesses` | {'int': 4281} |
| `chromeProfiles` | {'int': 4281} |
| `chromeRendererMaxPssKb` | {'int': 4281} |
| `chromeRendererPssKb` | {'int': 4281} |
| `chromeRenderers` | {'int': 4281} |
| `chromeTabs` | {'int': 4281} |
| `chromeTabsProbedProfiles` | {'int': 4281} |
| `chromeUtilityPssKb` | {'int': 4281} |
| `desktopPssKb` | {'int': 4281} |
| `hostPssKb` | {'int': 4281} |
| `initMode` | {'str': 4281} |
| `kind` | {'str': 4281} |
| `memAvailableKb` | {'int': 4281} |
| `memTotalKb` | {'int': 4281} |
| `memoryTuning` | {'bool': 4281} |
| `otherPssKb` | {'int': 4281} |
| `processes` | {'int': 4281} |
| `pssFallbackProcesses` | {'int': 4281} |
| `pssShmemKb` | {'int': 4281} |
| `shmemKb` | {'int': 4281} |
| `systemdProcesses` | {'int': 4281} |
| `systemdPssKb` | {'int': 4281} |
| `tmpfsDevShmKb` | {'int': 4281} |
| `tmpfsOtherKb` | {'int': 4281} |
| `tmpfsRunKb` | {'int': 4281} |
| `tmpfsRunUserKb` | {'int': 4281} |
| `tmpfsTailnetKb` | {'int': 4281} |
| `tmpfsTotalUsedKb` | {'int': 4281} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4281} |
| `boundedLogPssKb` | {'int': 4281} |
| `boxNodeOtherPssKb` | {'int': 4281} |
| `boxSystemPssKb` | {'int': 4281} |
| `cookiePersistPssKb` | {'int': 4281} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4281} |
| `desktopOtherPssKb` | {'int': 4281} |
| `egressTunnelPssKb` | {'int': 4281} |
| `execDaemonPrimaryPssKb` | {'int': 4281} |
| `execDaemonWindowProcesses` | {'int': 4281} |
| `execDaemonWindowPssKb` | {'int': 4281} |
| `exitWatchPssKb` | {'int': 4281} |
| `kind` | {'str': 4281} |
| `memoryTuning` | {'bool': 4281} |
| `memoryWatchPssKb` | {'int': 4281} |
| `picomPssKb` | {'int': 4281} |
| `playwrightServerPssKb` | {'int': 4281} |
| `playwrightWorkerPssKb` | {'int': 4281} |
| `sandHostPssKb` | {'int': 4281} |
| `sessionSyncPssKb` | {'int': 4281} |
| `storeFusePssKb` | {'int': 4281} |
| `supervisorPssKb` | {'int': 4281} |
| `systemdJournaldPssKb` | {'int': 4281} |
| `systemdOtherPssKb` | {'int': 4281} |
| `trustAnchorsPssKb` | {'int': 4281} |
| `uaGovernorPssKb` | {'int': 4281} |
| `unrecognizedNodeProcesses` | {'int': 4281} |
| `unrecognizedNodePssKb` | {'int': 4281} |
| `unrecognizedOtherPssKb` | {'int': 4281} |
| `webBotAuthPssKb` | {'int': 4281} |
| `websockifyPssKb` | {'int': 4281} |
| `windowRouterPssKb` | {'int': 4281} |
| `x11vncPssKb` | {'int': 4281} |
| `xfcePanelPssKb` | {'int': 4281} |
| `xfwm4PssKb` | {'int': 4281} |
| `xvfbPssKb` | {'int': 4281} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 912} |
| `kind` | {'str': 912} |
| `source` | {'str': 912} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4281 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
