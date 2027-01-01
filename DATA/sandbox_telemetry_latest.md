# sandbox_telemetry_parse — 2027-01-01 07:46:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5889127 lines=8408
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3799 |
| `process_role_sample` | 3799 |
| `store_fuse_start` | 798 |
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
| `chromeBrowserPssKb` | {'int': 3799} |
| `chromeGpuPssKb` | {'int': 3799} |
| `chromeOtherPssKb` | {'int': 3799} |
| `chromeProcesses` | {'int': 3799} |
| `chromeProfiles` | {'int': 3799} |
| `chromeRendererMaxPssKb` | {'int': 3799} |
| `chromeRendererPssKb` | {'int': 3799} |
| `chromeRenderers` | {'int': 3799} |
| `chromeTabs` | {'int': 3799} |
| `chromeTabsProbedProfiles` | {'int': 3799} |
| `chromeUtilityPssKb` | {'int': 3799} |
| `desktopPssKb` | {'int': 3799} |
| `hostPssKb` | {'int': 3799} |
| `initMode` | {'str': 3799} |
| `kind` | {'str': 3799} |
| `memAvailableKb` | {'int': 3799} |
| `memTotalKb` | {'int': 3799} |
| `memoryTuning` | {'bool': 3799} |
| `otherPssKb` | {'int': 3799} |
| `processes` | {'int': 3799} |
| `pssFallbackProcesses` | {'int': 3799} |
| `pssShmemKb` | {'int': 3799} |
| `shmemKb` | {'int': 3799} |
| `systemdProcesses` | {'int': 3799} |
| `systemdPssKb` | {'int': 3799} |
| `tmpfsDevShmKb` | {'int': 3799} |
| `tmpfsOtherKb` | {'int': 3799} |
| `tmpfsRunKb` | {'int': 3799} |
| `tmpfsRunUserKb` | {'int': 3799} |
| `tmpfsTailnetKb` | {'int': 3799} |
| `tmpfsTotalUsedKb` | {'int': 3799} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3799} |
| `boundedLogPssKb` | {'int': 3799} |
| `boxNodeOtherPssKb` | {'int': 3799} |
| `boxSystemPssKb` | {'int': 3799} |
| `cookiePersistPssKb` | {'int': 3799} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3799} |
| `desktopOtherPssKb` | {'int': 3799} |
| `egressTunnelPssKb` | {'int': 3799} |
| `execDaemonPrimaryPssKb` | {'int': 3799} |
| `execDaemonWindowProcesses` | {'int': 3799} |
| `execDaemonWindowPssKb` | {'int': 3799} |
| `exitWatchPssKb` | {'int': 3799} |
| `kind` | {'str': 3799} |
| `memoryTuning` | {'bool': 3799} |
| `memoryWatchPssKb` | {'int': 3799} |
| `picomPssKb` | {'int': 3799} |
| `playwrightServerPssKb` | {'int': 3799} |
| `playwrightWorkerPssKb` | {'int': 3799} |
| `sandHostPssKb` | {'int': 3799} |
| `sessionSyncPssKb` | {'int': 3799} |
| `storeFusePssKb` | {'int': 3799} |
| `supervisorPssKb` | {'int': 3799} |
| `systemdJournaldPssKb` | {'int': 3799} |
| `systemdOtherPssKb` | {'int': 3799} |
| `trustAnchorsPssKb` | {'int': 3799} |
| `uaGovernorPssKb` | {'int': 3799} |
| `unrecognizedNodeProcesses` | {'int': 3799} |
| `unrecognizedNodePssKb` | {'int': 3799} |
| `unrecognizedOtherPssKb` | {'int': 3799} |
| `webBotAuthPssKb` | {'int': 3799} |
| `websockifyPssKb` | {'int': 3799} |
| `windowRouterPssKb` | {'int': 3799} |
| `x11vncPssKb` | {'int': 3799} |
| `xfcePanelPssKb` | {'int': 3799} |
| `xfwm4PssKb` | {'int': 3799} |
| `xvfbPssKb` | {'int': 3799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 798} |
| `kind` | {'str': 798} |
| `source` | {'str': 798} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3799 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
