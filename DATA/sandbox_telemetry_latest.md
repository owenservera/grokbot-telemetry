# sandbox_telemetry_parse — 2027-01-02 16:04:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7967046 lines=11381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5139 |
| `process_role_sample` | 5139 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5139} |
| `chromeGpuPssKb` | {'int': 5139} |
| `chromeOtherPssKb` | {'int': 5139} |
| `chromeProcesses` | {'int': 5139} |
| `chromeProfiles` | {'int': 5139} |
| `chromeRendererMaxPssKb` | {'int': 5139} |
| `chromeRendererPssKb` | {'int': 5139} |
| `chromeRenderers` | {'int': 5139} |
| `chromeTabs` | {'int': 5139} |
| `chromeTabsProbedProfiles` | {'int': 5139} |
| `chromeUtilityPssKb` | {'int': 5139} |
| `desktopPssKb` | {'int': 5139} |
| `hostPssKb` | {'int': 5139} |
| `initMode` | {'str': 5139} |
| `kind` | {'str': 5139} |
| `memAvailableKb` | {'int': 5139} |
| `memTotalKb` | {'int': 5139} |
| `memoryTuning` | {'bool': 5139} |
| `otherPssKb` | {'int': 5139} |
| `processes` | {'int': 5139} |
| `pssFallbackProcesses` | {'int': 5139} |
| `pssShmemKb` | {'int': 5139} |
| `shmemKb` | {'int': 5139} |
| `systemdProcesses` | {'int': 5139} |
| `systemdPssKb` | {'int': 5139} |
| `tmpfsDevShmKb` | {'int': 5139} |
| `tmpfsOtherKb` | {'int': 5139} |
| `tmpfsRunKb` | {'int': 5139} |
| `tmpfsRunUserKb` | {'int': 5139} |
| `tmpfsTailnetKb` | {'int': 5139} |
| `tmpfsTotalUsedKb` | {'int': 5139} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5139} |
| `boundedLogPssKb` | {'int': 5139} |
| `boxNodeOtherPssKb` | {'int': 5139} |
| `boxSystemPssKb` | {'int': 5139} |
| `cookiePersistPssKb` | {'int': 5139} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5139} |
| `desktopOtherPssKb` | {'int': 5139} |
| `egressTunnelPssKb` | {'int': 5139} |
| `execDaemonPrimaryPssKb` | {'int': 5139} |
| `execDaemonWindowProcesses` | {'int': 5139} |
| `execDaemonWindowPssKb` | {'int': 5139} |
| `exitWatchPssKb` | {'int': 5139} |
| `kind` | {'str': 5139} |
| `memoryTuning` | {'bool': 5139} |
| `memoryWatchPssKb` | {'int': 5139} |
| `picomPssKb` | {'int': 5139} |
| `playwrightServerPssKb` | {'int': 5139} |
| `playwrightWorkerPssKb` | {'int': 5139} |
| `sandHostPssKb` | {'int': 5139} |
| `sessionSyncPssKb` | {'int': 5139} |
| `storeFusePssKb` | {'int': 5139} |
| `supervisorPssKb` | {'int': 5139} |
| `systemdJournaldPssKb` | {'int': 5139} |
| `systemdOtherPssKb` | {'int': 5139} |
| `trustAnchorsPssKb` | {'int': 5139} |
| `uaGovernorPssKb` | {'int': 5139} |
| `unrecognizedNodeProcesses` | {'int': 5139} |
| `unrecognizedNodePssKb` | {'int': 5139} |
| `unrecognizedOtherPssKb` | {'int': 5139} |
| `webBotAuthPssKb` | {'int': 5139} |
| `websockifyPssKb` | {'int': 5139} |
| `windowRouterPssKb` | {'int': 5139} |
| `x11vncPssKb` | {'int': 5139} |
| `xfcePanelPssKb` | {'int': 5139} |
| `xfwm4PssKb` | {'int': 5139} |
| `xvfbPssKb` | {'int': 5139} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5139 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
