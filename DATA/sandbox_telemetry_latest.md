# sandbox_telemetry_parse — 2027-01-02 08:57:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7498837 lines=10714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4837 |
| `process_role_sample` | 4837 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4837} |
| `chromeGpuPssKb` | {'int': 4837} |
| `chromeOtherPssKb` | {'int': 4837} |
| `chromeProcesses` | {'int': 4837} |
| `chromeProfiles` | {'int': 4837} |
| `chromeRendererMaxPssKb` | {'int': 4837} |
| `chromeRendererPssKb` | {'int': 4837} |
| `chromeRenderers` | {'int': 4837} |
| `chromeTabs` | {'int': 4837} |
| `chromeTabsProbedProfiles` | {'int': 4837} |
| `chromeUtilityPssKb` | {'int': 4837} |
| `desktopPssKb` | {'int': 4837} |
| `hostPssKb` | {'int': 4837} |
| `initMode` | {'str': 4837} |
| `kind` | {'str': 4837} |
| `memAvailableKb` | {'int': 4837} |
| `memTotalKb` | {'int': 4837} |
| `memoryTuning` | {'bool': 4837} |
| `otherPssKb` | {'int': 4837} |
| `processes` | {'int': 4837} |
| `pssFallbackProcesses` | {'int': 4837} |
| `pssShmemKb` | {'int': 4837} |
| `shmemKb` | {'int': 4837} |
| `systemdProcesses` | {'int': 4837} |
| `systemdPssKb` | {'int': 4837} |
| `tmpfsDevShmKb` | {'int': 4837} |
| `tmpfsOtherKb` | {'int': 4837} |
| `tmpfsRunKb` | {'int': 4837} |
| `tmpfsRunUserKb` | {'int': 4837} |
| `tmpfsTailnetKb` | {'int': 4837} |
| `tmpfsTotalUsedKb` | {'int': 4837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4837} |
| `boundedLogPssKb` | {'int': 4837} |
| `boxNodeOtherPssKb` | {'int': 4837} |
| `boxSystemPssKb` | {'int': 4837} |
| `cookiePersistPssKb` | {'int': 4837} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4837} |
| `desktopOtherPssKb` | {'int': 4837} |
| `egressTunnelPssKb` | {'int': 4837} |
| `execDaemonPrimaryPssKb` | {'int': 4837} |
| `execDaemonWindowProcesses` | {'int': 4837} |
| `execDaemonWindowPssKb` | {'int': 4837} |
| `exitWatchPssKb` | {'int': 4837} |
| `kind` | {'str': 4837} |
| `memoryTuning` | {'bool': 4837} |
| `memoryWatchPssKb` | {'int': 4837} |
| `picomPssKb` | {'int': 4837} |
| `playwrightServerPssKb` | {'int': 4837} |
| `playwrightWorkerPssKb` | {'int': 4837} |
| `sandHostPssKb` | {'int': 4837} |
| `sessionSyncPssKb` | {'int': 4837} |
| `storeFusePssKb` | {'int': 4837} |
| `supervisorPssKb` | {'int': 4837} |
| `systemdJournaldPssKb` | {'int': 4837} |
| `systemdOtherPssKb` | {'int': 4837} |
| `trustAnchorsPssKb` | {'int': 4837} |
| `uaGovernorPssKb` | {'int': 4837} |
| `unrecognizedNodeProcesses` | {'int': 4837} |
| `unrecognizedNodePssKb` | {'int': 4837} |
| `unrecognizedOtherPssKb` | {'int': 4837} |
| `webBotAuthPssKb` | {'int': 4837} |
| `websockifyPssKb` | {'int': 4837} |
| `windowRouterPssKb` | {'int': 4837} |
| `x11vncPssKb` | {'int': 4837} |
| `xfcePanelPssKb` | {'int': 4837} |
| `xfwm4PssKb` | {'int': 4837} |
| `xvfbPssKb` | {'int': 4837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
