# sandbox_telemetry_parse — 2027-01-01 16:50:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6469090 lines=9239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4173 |
| `process_role_sample` | 4173 |
| `store_fuse_start` | 881 |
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
| `chromeBrowserPssKb` | {'int': 4173} |
| `chromeGpuPssKb` | {'int': 4173} |
| `chromeOtherPssKb` | {'int': 4173} |
| `chromeProcesses` | {'int': 4173} |
| `chromeProfiles` | {'int': 4173} |
| `chromeRendererMaxPssKb` | {'int': 4173} |
| `chromeRendererPssKb` | {'int': 4173} |
| `chromeRenderers` | {'int': 4173} |
| `chromeTabs` | {'int': 4173} |
| `chromeTabsProbedProfiles` | {'int': 4173} |
| `chromeUtilityPssKb` | {'int': 4173} |
| `desktopPssKb` | {'int': 4173} |
| `hostPssKb` | {'int': 4173} |
| `initMode` | {'str': 4173} |
| `kind` | {'str': 4173} |
| `memAvailableKb` | {'int': 4173} |
| `memTotalKb` | {'int': 4173} |
| `memoryTuning` | {'bool': 4173} |
| `otherPssKb` | {'int': 4173} |
| `processes` | {'int': 4173} |
| `pssFallbackProcesses` | {'int': 4173} |
| `pssShmemKb` | {'int': 4173} |
| `shmemKb` | {'int': 4173} |
| `systemdProcesses` | {'int': 4173} |
| `systemdPssKb` | {'int': 4173} |
| `tmpfsDevShmKb` | {'int': 4173} |
| `tmpfsOtherKb` | {'int': 4173} |
| `tmpfsRunKb` | {'int': 4173} |
| `tmpfsRunUserKb` | {'int': 4173} |
| `tmpfsTailnetKb` | {'int': 4173} |
| `tmpfsTotalUsedKb` | {'int': 4173} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4173} |
| `boundedLogPssKb` | {'int': 4173} |
| `boxNodeOtherPssKb` | {'int': 4173} |
| `boxSystemPssKb` | {'int': 4173} |
| `cookiePersistPssKb` | {'int': 4173} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4173} |
| `desktopOtherPssKb` | {'int': 4173} |
| `egressTunnelPssKb` | {'int': 4173} |
| `execDaemonPrimaryPssKb` | {'int': 4173} |
| `execDaemonWindowProcesses` | {'int': 4173} |
| `execDaemonWindowPssKb` | {'int': 4173} |
| `exitWatchPssKb` | {'int': 4173} |
| `kind` | {'str': 4173} |
| `memoryTuning` | {'bool': 4173} |
| `memoryWatchPssKb` | {'int': 4173} |
| `picomPssKb` | {'int': 4173} |
| `playwrightServerPssKb` | {'int': 4173} |
| `playwrightWorkerPssKb` | {'int': 4173} |
| `sandHostPssKb` | {'int': 4173} |
| `sessionSyncPssKb` | {'int': 4173} |
| `storeFusePssKb` | {'int': 4173} |
| `supervisorPssKb` | {'int': 4173} |
| `systemdJournaldPssKb` | {'int': 4173} |
| `systemdOtherPssKb` | {'int': 4173} |
| `trustAnchorsPssKb` | {'int': 4173} |
| `uaGovernorPssKb` | {'int': 4173} |
| `unrecognizedNodeProcesses` | {'int': 4173} |
| `unrecognizedNodePssKb` | {'int': 4173} |
| `unrecognizedOtherPssKb` | {'int': 4173} |
| `webBotAuthPssKb` | {'int': 4173} |
| `websockifyPssKb` | {'int': 4173} |
| `windowRouterPssKb` | {'int': 4173} |
| `x11vncPssKb` | {'int': 4173} |
| `xfcePanelPssKb` | {'int': 4173} |
| `xfwm4PssKb` | {'int': 4173} |
| `xvfbPssKb` | {'int': 4173} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 881} |
| `kind` | {'str': 881} |
| `source` | {'str': 881} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4173 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
