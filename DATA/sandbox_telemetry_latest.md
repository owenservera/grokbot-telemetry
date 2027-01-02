# sandbox_telemetry_parse — 2027-01-02 04:06:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7185568 lines=10266
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4635 |
| `process_role_sample` | 4635 |
| `store_fuse_start` | 984 |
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
| `chromeBrowserPssKb` | {'int': 4635} |
| `chromeGpuPssKb` | {'int': 4635} |
| `chromeOtherPssKb` | {'int': 4635} |
| `chromeProcesses` | {'int': 4635} |
| `chromeProfiles` | {'int': 4635} |
| `chromeRendererMaxPssKb` | {'int': 4635} |
| `chromeRendererPssKb` | {'int': 4635} |
| `chromeRenderers` | {'int': 4635} |
| `chromeTabs` | {'int': 4635} |
| `chromeTabsProbedProfiles` | {'int': 4635} |
| `chromeUtilityPssKb` | {'int': 4635} |
| `desktopPssKb` | {'int': 4635} |
| `hostPssKb` | {'int': 4635} |
| `initMode` | {'str': 4635} |
| `kind` | {'str': 4635} |
| `memAvailableKb` | {'int': 4635} |
| `memTotalKb` | {'int': 4635} |
| `memoryTuning` | {'bool': 4635} |
| `otherPssKb` | {'int': 4635} |
| `processes` | {'int': 4635} |
| `pssFallbackProcesses` | {'int': 4635} |
| `pssShmemKb` | {'int': 4635} |
| `shmemKb` | {'int': 4635} |
| `systemdProcesses` | {'int': 4635} |
| `systemdPssKb` | {'int': 4635} |
| `tmpfsDevShmKb` | {'int': 4635} |
| `tmpfsOtherKb` | {'int': 4635} |
| `tmpfsRunKb` | {'int': 4635} |
| `tmpfsRunUserKb` | {'int': 4635} |
| `tmpfsTailnetKb` | {'int': 4635} |
| `tmpfsTotalUsedKb` | {'int': 4635} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4635} |
| `boundedLogPssKb` | {'int': 4635} |
| `boxNodeOtherPssKb` | {'int': 4635} |
| `boxSystemPssKb` | {'int': 4635} |
| `cookiePersistPssKb` | {'int': 4635} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4635} |
| `desktopOtherPssKb` | {'int': 4635} |
| `egressTunnelPssKb` | {'int': 4635} |
| `execDaemonPrimaryPssKb` | {'int': 4635} |
| `execDaemonWindowProcesses` | {'int': 4635} |
| `execDaemonWindowPssKb` | {'int': 4635} |
| `exitWatchPssKb` | {'int': 4635} |
| `kind` | {'str': 4635} |
| `memoryTuning` | {'bool': 4635} |
| `memoryWatchPssKb` | {'int': 4635} |
| `picomPssKb` | {'int': 4635} |
| `playwrightServerPssKb` | {'int': 4635} |
| `playwrightWorkerPssKb` | {'int': 4635} |
| `sandHostPssKb` | {'int': 4635} |
| `sessionSyncPssKb` | {'int': 4635} |
| `storeFusePssKb` | {'int': 4635} |
| `supervisorPssKb` | {'int': 4635} |
| `systemdJournaldPssKb` | {'int': 4635} |
| `systemdOtherPssKb` | {'int': 4635} |
| `trustAnchorsPssKb` | {'int': 4635} |
| `uaGovernorPssKb` | {'int': 4635} |
| `unrecognizedNodeProcesses` | {'int': 4635} |
| `unrecognizedNodePssKb` | {'int': 4635} |
| `unrecognizedOtherPssKb` | {'int': 4635} |
| `webBotAuthPssKb` | {'int': 4635} |
| `websockifyPssKb` | {'int': 4635} |
| `windowRouterPssKb` | {'int': 4635} |
| `x11vncPssKb` | {'int': 4635} |
| `xfcePanelPssKb` | {'int': 4635} |
| `xfwm4PssKb` | {'int': 4635} |
| `xvfbPssKb` | {'int': 4635} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 984} |
| `kind` | {'str': 984} |
| `source` | {'str': 984} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4635 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
