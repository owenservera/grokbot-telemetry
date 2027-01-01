# sandbox_telemetry_parse — 2027-01-01 23:46:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6896065 lines=9857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4448 |
| `process_role_sample` | 4448 |
| `store_fuse_start` | 949 |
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
| `chromeBrowserPssKb` | {'int': 4448} |
| `chromeGpuPssKb` | {'int': 4448} |
| `chromeOtherPssKb` | {'int': 4448} |
| `chromeProcesses` | {'int': 4448} |
| `chromeProfiles` | {'int': 4448} |
| `chromeRendererMaxPssKb` | {'int': 4448} |
| `chromeRendererPssKb` | {'int': 4448} |
| `chromeRenderers` | {'int': 4448} |
| `chromeTabs` | {'int': 4448} |
| `chromeTabsProbedProfiles` | {'int': 4448} |
| `chromeUtilityPssKb` | {'int': 4448} |
| `desktopPssKb` | {'int': 4448} |
| `hostPssKb` | {'int': 4448} |
| `initMode` | {'str': 4448} |
| `kind` | {'str': 4448} |
| `memAvailableKb` | {'int': 4448} |
| `memTotalKb` | {'int': 4448} |
| `memoryTuning` | {'bool': 4448} |
| `otherPssKb` | {'int': 4448} |
| `processes` | {'int': 4448} |
| `pssFallbackProcesses` | {'int': 4448} |
| `pssShmemKb` | {'int': 4448} |
| `shmemKb` | {'int': 4448} |
| `systemdProcesses` | {'int': 4448} |
| `systemdPssKb` | {'int': 4448} |
| `tmpfsDevShmKb` | {'int': 4448} |
| `tmpfsOtherKb` | {'int': 4448} |
| `tmpfsRunKb` | {'int': 4448} |
| `tmpfsRunUserKb` | {'int': 4448} |
| `tmpfsTailnetKb` | {'int': 4448} |
| `tmpfsTotalUsedKb` | {'int': 4448} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4448} |
| `boundedLogPssKb` | {'int': 4448} |
| `boxNodeOtherPssKb` | {'int': 4448} |
| `boxSystemPssKb` | {'int': 4448} |
| `cookiePersistPssKb` | {'int': 4448} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4448} |
| `desktopOtherPssKb` | {'int': 4448} |
| `egressTunnelPssKb` | {'int': 4448} |
| `execDaemonPrimaryPssKb` | {'int': 4448} |
| `execDaemonWindowProcesses` | {'int': 4448} |
| `execDaemonWindowPssKb` | {'int': 4448} |
| `exitWatchPssKb` | {'int': 4448} |
| `kind` | {'str': 4448} |
| `memoryTuning` | {'bool': 4448} |
| `memoryWatchPssKb` | {'int': 4448} |
| `picomPssKb` | {'int': 4448} |
| `playwrightServerPssKb` | {'int': 4448} |
| `playwrightWorkerPssKb` | {'int': 4448} |
| `sandHostPssKb` | {'int': 4448} |
| `sessionSyncPssKb` | {'int': 4448} |
| `storeFusePssKb` | {'int': 4448} |
| `supervisorPssKb` | {'int': 4448} |
| `systemdJournaldPssKb` | {'int': 4448} |
| `systemdOtherPssKb` | {'int': 4448} |
| `trustAnchorsPssKb` | {'int': 4448} |
| `uaGovernorPssKb` | {'int': 4448} |
| `unrecognizedNodeProcesses` | {'int': 4448} |
| `unrecognizedNodePssKb` | {'int': 4448} |
| `unrecognizedOtherPssKb` | {'int': 4448} |
| `webBotAuthPssKb` | {'int': 4448} |
| `websockifyPssKb` | {'int': 4448} |
| `windowRouterPssKb` | {'int': 4448} |
| `x11vncPssKb` | {'int': 4448} |
| `xfcePanelPssKb` | {'int': 4448} |
| `xfwm4PssKb` | {'int': 4448} |
| `xvfbPssKb` | {'int': 4448} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 949} |
| `kind` | {'str': 949} |
| `source` | {'str': 949} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4448 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
