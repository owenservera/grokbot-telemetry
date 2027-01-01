# sandbox_telemetry_parse — 2027-01-01 01:41:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5490097 lines=7831
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3542 |
| `process_role_sample` | 3542 |
| `store_fuse_start` | 735 |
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
| `chromeBrowserPssKb` | {'int': 3542} |
| `chromeGpuPssKb` | {'int': 3542} |
| `chromeOtherPssKb` | {'int': 3542} |
| `chromeProcesses` | {'int': 3542} |
| `chromeProfiles` | {'int': 3542} |
| `chromeRendererMaxPssKb` | {'int': 3542} |
| `chromeRendererPssKb` | {'int': 3542} |
| `chromeRenderers` | {'int': 3542} |
| `chromeTabs` | {'int': 3542} |
| `chromeTabsProbedProfiles` | {'int': 3542} |
| `chromeUtilityPssKb` | {'int': 3542} |
| `desktopPssKb` | {'int': 3542} |
| `hostPssKb` | {'int': 3542} |
| `initMode` | {'str': 3542} |
| `kind` | {'str': 3542} |
| `memAvailableKb` | {'int': 3542} |
| `memTotalKb` | {'int': 3542} |
| `memoryTuning` | {'bool': 3542} |
| `otherPssKb` | {'int': 3542} |
| `processes` | {'int': 3542} |
| `pssFallbackProcesses` | {'int': 3542} |
| `pssShmemKb` | {'int': 3542} |
| `shmemKb` | {'int': 3542} |
| `systemdProcesses` | {'int': 3542} |
| `systemdPssKb` | {'int': 3542} |
| `tmpfsDevShmKb` | {'int': 3542} |
| `tmpfsOtherKb` | {'int': 3542} |
| `tmpfsRunKb` | {'int': 3542} |
| `tmpfsRunUserKb` | {'int': 3542} |
| `tmpfsTailnetKb` | {'int': 3542} |
| `tmpfsTotalUsedKb` | {'int': 3542} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3542} |
| `boundedLogPssKb` | {'int': 3542} |
| `boxNodeOtherPssKb` | {'int': 3542} |
| `boxSystemPssKb` | {'int': 3542} |
| `cookiePersistPssKb` | {'int': 3542} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3542} |
| `desktopOtherPssKb` | {'int': 3542} |
| `egressTunnelPssKb` | {'int': 3542} |
| `execDaemonPrimaryPssKb` | {'int': 3542} |
| `execDaemonWindowProcesses` | {'int': 3542} |
| `execDaemonWindowPssKb` | {'int': 3542} |
| `exitWatchPssKb` | {'int': 3542} |
| `kind` | {'str': 3542} |
| `memoryTuning` | {'bool': 3542} |
| `memoryWatchPssKb` | {'int': 3542} |
| `picomPssKb` | {'int': 3542} |
| `playwrightServerPssKb` | {'int': 3542} |
| `playwrightWorkerPssKb` | {'int': 3542} |
| `sandHostPssKb` | {'int': 3542} |
| `sessionSyncPssKb` | {'int': 3542} |
| `storeFusePssKb` | {'int': 3542} |
| `supervisorPssKb` | {'int': 3542} |
| `systemdJournaldPssKb` | {'int': 3542} |
| `systemdOtherPssKb` | {'int': 3542} |
| `trustAnchorsPssKb` | {'int': 3542} |
| `uaGovernorPssKb` | {'int': 3542} |
| `unrecognizedNodeProcesses` | {'int': 3542} |
| `unrecognizedNodePssKb` | {'int': 3542} |
| `unrecognizedOtherPssKb` | {'int': 3542} |
| `webBotAuthPssKb` | {'int': 3542} |
| `websockifyPssKb` | {'int': 3542} |
| `windowRouterPssKb` | {'int': 3542} |
| `x11vncPssKb` | {'int': 3542} |
| `xfcePanelPssKb` | {'int': 3542} |
| `xfwm4PssKb` | {'int': 3542} |
| `xvfbPssKb` | {'int': 3542} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 735} |
| `kind` | {'str': 735} |
| `source` | {'str': 735} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3542 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
