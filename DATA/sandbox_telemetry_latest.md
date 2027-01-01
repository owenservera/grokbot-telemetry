# sandbox_telemetry_parse — 2027-01-01 01:32:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5482276 lines=7819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3537 |
| `process_role_sample` | 3537 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3537} |
| `chromeGpuPssKb` | {'int': 3537} |
| `chromeOtherPssKb` | {'int': 3537} |
| `chromeProcesses` | {'int': 3537} |
| `chromeProfiles` | {'int': 3537} |
| `chromeRendererMaxPssKb` | {'int': 3537} |
| `chromeRendererPssKb` | {'int': 3537} |
| `chromeRenderers` | {'int': 3537} |
| `chromeTabs` | {'int': 3537} |
| `chromeTabsProbedProfiles` | {'int': 3537} |
| `chromeUtilityPssKb` | {'int': 3537} |
| `desktopPssKb` | {'int': 3537} |
| `hostPssKb` | {'int': 3537} |
| `initMode` | {'str': 3537} |
| `kind` | {'str': 3537} |
| `memAvailableKb` | {'int': 3537} |
| `memTotalKb` | {'int': 3537} |
| `memoryTuning` | {'bool': 3537} |
| `otherPssKb` | {'int': 3537} |
| `processes` | {'int': 3537} |
| `pssFallbackProcesses` | {'int': 3537} |
| `pssShmemKb` | {'int': 3537} |
| `shmemKb` | {'int': 3537} |
| `systemdProcesses` | {'int': 3537} |
| `systemdPssKb` | {'int': 3537} |
| `tmpfsDevShmKb` | {'int': 3537} |
| `tmpfsOtherKb` | {'int': 3537} |
| `tmpfsRunKb` | {'int': 3537} |
| `tmpfsRunUserKb` | {'int': 3537} |
| `tmpfsTailnetKb` | {'int': 3537} |
| `tmpfsTotalUsedKb` | {'int': 3537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3537} |
| `boundedLogPssKb` | {'int': 3537} |
| `boxNodeOtherPssKb` | {'int': 3537} |
| `boxSystemPssKb` | {'int': 3537} |
| `cookiePersistPssKb` | {'int': 3537} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3537} |
| `desktopOtherPssKb` | {'int': 3537} |
| `egressTunnelPssKb` | {'int': 3537} |
| `execDaemonPrimaryPssKb` | {'int': 3537} |
| `execDaemonWindowProcesses` | {'int': 3537} |
| `execDaemonWindowPssKb` | {'int': 3537} |
| `exitWatchPssKb` | {'int': 3537} |
| `kind` | {'str': 3537} |
| `memoryTuning` | {'bool': 3537} |
| `memoryWatchPssKb` | {'int': 3537} |
| `picomPssKb` | {'int': 3537} |
| `playwrightServerPssKb` | {'int': 3537} |
| `playwrightWorkerPssKb` | {'int': 3537} |
| `sandHostPssKb` | {'int': 3537} |
| `sessionSyncPssKb` | {'int': 3537} |
| `storeFusePssKb` | {'int': 3537} |
| `supervisorPssKb` | {'int': 3537} |
| `systemdJournaldPssKb` | {'int': 3537} |
| `systemdOtherPssKb` | {'int': 3537} |
| `trustAnchorsPssKb` | {'int': 3537} |
| `uaGovernorPssKb` | {'int': 3537} |
| `unrecognizedNodeProcesses` | {'int': 3537} |
| `unrecognizedNodePssKb` | {'int': 3537} |
| `unrecognizedOtherPssKb` | {'int': 3537} |
| `webBotAuthPssKb` | {'int': 3537} |
| `websockifyPssKb` | {'int': 3537} |
| `windowRouterPssKb` | {'int': 3537} |
| `x11vncPssKb` | {'int': 3537} |
| `xfcePanelPssKb` | {'int': 3537} |
| `xfwm4PssKb` | {'int': 3537} |
| `xvfbPssKb` | {'int': 3537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
