# sandbox_telemetry_parse — 2027-01-01 19:27:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6623185 lines=9467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4272 |
| `process_role_sample` | 4272 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 4272} |
| `chromeGpuPssKb` | {'int': 4272} |
| `chromeOtherPssKb` | {'int': 4272} |
| `chromeProcesses` | {'int': 4272} |
| `chromeProfiles` | {'int': 4272} |
| `chromeRendererMaxPssKb` | {'int': 4272} |
| `chromeRendererPssKb` | {'int': 4272} |
| `chromeRenderers` | {'int': 4272} |
| `chromeTabs` | {'int': 4272} |
| `chromeTabsProbedProfiles` | {'int': 4272} |
| `chromeUtilityPssKb` | {'int': 4272} |
| `desktopPssKb` | {'int': 4272} |
| `hostPssKb` | {'int': 4272} |
| `initMode` | {'str': 4272} |
| `kind` | {'str': 4272} |
| `memAvailableKb` | {'int': 4272} |
| `memTotalKb` | {'int': 4272} |
| `memoryTuning` | {'bool': 4272} |
| `otherPssKb` | {'int': 4272} |
| `processes` | {'int': 4272} |
| `pssFallbackProcesses` | {'int': 4272} |
| `pssShmemKb` | {'int': 4272} |
| `shmemKb` | {'int': 4272} |
| `systemdProcesses` | {'int': 4272} |
| `systemdPssKb` | {'int': 4272} |
| `tmpfsDevShmKb` | {'int': 4272} |
| `tmpfsOtherKb` | {'int': 4272} |
| `tmpfsRunKb` | {'int': 4272} |
| `tmpfsRunUserKb` | {'int': 4272} |
| `tmpfsTailnetKb` | {'int': 4272} |
| `tmpfsTotalUsedKb` | {'int': 4272} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4272} |
| `boundedLogPssKb` | {'int': 4272} |
| `boxNodeOtherPssKb` | {'int': 4272} |
| `boxSystemPssKb` | {'int': 4272} |
| `cookiePersistPssKb` | {'int': 4272} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4272} |
| `desktopOtherPssKb` | {'int': 4272} |
| `egressTunnelPssKb` | {'int': 4272} |
| `execDaemonPrimaryPssKb` | {'int': 4272} |
| `execDaemonWindowProcesses` | {'int': 4272} |
| `execDaemonWindowPssKb` | {'int': 4272} |
| `exitWatchPssKb` | {'int': 4272} |
| `kind` | {'str': 4272} |
| `memoryTuning` | {'bool': 4272} |
| `memoryWatchPssKb` | {'int': 4272} |
| `picomPssKb` | {'int': 4272} |
| `playwrightServerPssKb` | {'int': 4272} |
| `playwrightWorkerPssKb` | {'int': 4272} |
| `sandHostPssKb` | {'int': 4272} |
| `sessionSyncPssKb` | {'int': 4272} |
| `storeFusePssKb` | {'int': 4272} |
| `supervisorPssKb` | {'int': 4272} |
| `systemdJournaldPssKb` | {'int': 4272} |
| `systemdOtherPssKb` | {'int': 4272} |
| `trustAnchorsPssKb` | {'int': 4272} |
| `uaGovernorPssKb` | {'int': 4272} |
| `unrecognizedNodeProcesses` | {'int': 4272} |
| `unrecognizedNodePssKb` | {'int': 4272} |
| `unrecognizedOtherPssKb` | {'int': 4272} |
| `webBotAuthPssKb` | {'int': 4272} |
| `websockifyPssKb` | {'int': 4272} |
| `windowRouterPssKb` | {'int': 4272} |
| `x11vncPssKb` | {'int': 4272} |
| `xfcePanelPssKb` | {'int': 4272} |
| `xfwm4PssKb` | {'int': 4272} |
| `xvfbPssKb` | {'int': 4272} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4272 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
