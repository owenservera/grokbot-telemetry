# sandbox_telemetry_parse — 2027-01-02 14:41:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7874255 lines=11252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5079 |
| `process_role_sample` | 5079 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 5079} |
| `chromeGpuPssKb` | {'int': 5079} |
| `chromeOtherPssKb` | {'int': 5079} |
| `chromeProcesses` | {'int': 5079} |
| `chromeProfiles` | {'int': 5079} |
| `chromeRendererMaxPssKb` | {'int': 5079} |
| `chromeRendererPssKb` | {'int': 5079} |
| `chromeRenderers` | {'int': 5079} |
| `chromeTabs` | {'int': 5079} |
| `chromeTabsProbedProfiles` | {'int': 5079} |
| `chromeUtilityPssKb` | {'int': 5079} |
| `desktopPssKb` | {'int': 5079} |
| `hostPssKb` | {'int': 5079} |
| `initMode` | {'str': 5079} |
| `kind` | {'str': 5079} |
| `memAvailableKb` | {'int': 5079} |
| `memTotalKb` | {'int': 5079} |
| `memoryTuning` | {'bool': 5079} |
| `otherPssKb` | {'int': 5079} |
| `processes` | {'int': 5079} |
| `pssFallbackProcesses` | {'int': 5079} |
| `pssShmemKb` | {'int': 5079} |
| `shmemKb` | {'int': 5079} |
| `systemdProcesses` | {'int': 5079} |
| `systemdPssKb` | {'int': 5079} |
| `tmpfsDevShmKb` | {'int': 5079} |
| `tmpfsOtherKb` | {'int': 5079} |
| `tmpfsRunKb` | {'int': 5079} |
| `tmpfsRunUserKb` | {'int': 5079} |
| `tmpfsTailnetKb` | {'int': 5079} |
| `tmpfsTotalUsedKb` | {'int': 5079} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5079} |
| `boundedLogPssKb` | {'int': 5079} |
| `boxNodeOtherPssKb` | {'int': 5079} |
| `boxSystemPssKb` | {'int': 5079} |
| `cookiePersistPssKb` | {'int': 5079} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5079} |
| `desktopOtherPssKb` | {'int': 5079} |
| `egressTunnelPssKb` | {'int': 5079} |
| `execDaemonPrimaryPssKb` | {'int': 5079} |
| `execDaemonWindowProcesses` | {'int': 5079} |
| `execDaemonWindowPssKb` | {'int': 5079} |
| `exitWatchPssKb` | {'int': 5079} |
| `kind` | {'str': 5079} |
| `memoryTuning` | {'bool': 5079} |
| `memoryWatchPssKb` | {'int': 5079} |
| `picomPssKb` | {'int': 5079} |
| `playwrightServerPssKb` | {'int': 5079} |
| `playwrightWorkerPssKb` | {'int': 5079} |
| `sandHostPssKb` | {'int': 5079} |
| `sessionSyncPssKb` | {'int': 5079} |
| `storeFusePssKb` | {'int': 5079} |
| `supervisorPssKb` | {'int': 5079} |
| `systemdJournaldPssKb` | {'int': 5079} |
| `systemdOtherPssKb` | {'int': 5079} |
| `trustAnchorsPssKb` | {'int': 5079} |
| `uaGovernorPssKb` | {'int': 5079} |
| `unrecognizedNodeProcesses` | {'int': 5079} |
| `unrecognizedNodePssKb` | {'int': 5079} |
| `unrecognizedOtherPssKb` | {'int': 5079} |
| `webBotAuthPssKb` | {'int': 5079} |
| `websockifyPssKb` | {'int': 5079} |
| `windowRouterPssKb` | {'int': 5079} |
| `x11vncPssKb` | {'int': 5079} |
| `xfcePanelPssKb` | {'int': 5079} |
| `xfwm4PssKb` | {'int': 5079} |
| `xvfbPssKb` | {'int': 5079} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5079 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
