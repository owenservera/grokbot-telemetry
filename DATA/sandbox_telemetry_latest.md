# sandbox_telemetry_parse — 2027-01-02 15:14:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7897656 lines=11287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5094 |
| `process_role_sample` | 5094 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 5094} |
| `chromeGpuPssKb` | {'int': 5094} |
| `chromeOtherPssKb` | {'int': 5094} |
| `chromeProcesses` | {'int': 5094} |
| `chromeProfiles` | {'int': 5094} |
| `chromeRendererMaxPssKb` | {'int': 5094} |
| `chromeRendererPssKb` | {'int': 5094} |
| `chromeRenderers` | {'int': 5094} |
| `chromeTabs` | {'int': 5094} |
| `chromeTabsProbedProfiles` | {'int': 5094} |
| `chromeUtilityPssKb` | {'int': 5094} |
| `desktopPssKb` | {'int': 5094} |
| `hostPssKb` | {'int': 5094} |
| `initMode` | {'str': 5094} |
| `kind` | {'str': 5094} |
| `memAvailableKb` | {'int': 5094} |
| `memTotalKb` | {'int': 5094} |
| `memoryTuning` | {'bool': 5094} |
| `otherPssKb` | {'int': 5094} |
| `processes` | {'int': 5094} |
| `pssFallbackProcesses` | {'int': 5094} |
| `pssShmemKb` | {'int': 5094} |
| `shmemKb` | {'int': 5094} |
| `systemdProcesses` | {'int': 5094} |
| `systemdPssKb` | {'int': 5094} |
| `tmpfsDevShmKb` | {'int': 5094} |
| `tmpfsOtherKb` | {'int': 5094} |
| `tmpfsRunKb` | {'int': 5094} |
| `tmpfsRunUserKb` | {'int': 5094} |
| `tmpfsTailnetKb` | {'int': 5094} |
| `tmpfsTotalUsedKb` | {'int': 5094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5094} |
| `boundedLogPssKb` | {'int': 5094} |
| `boxNodeOtherPssKb` | {'int': 5094} |
| `boxSystemPssKb` | {'int': 5094} |
| `cookiePersistPssKb` | {'int': 5094} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5094} |
| `desktopOtherPssKb` | {'int': 5094} |
| `egressTunnelPssKb` | {'int': 5094} |
| `execDaemonPrimaryPssKb` | {'int': 5094} |
| `execDaemonWindowProcesses` | {'int': 5094} |
| `execDaemonWindowPssKb` | {'int': 5094} |
| `exitWatchPssKb` | {'int': 5094} |
| `kind` | {'str': 5094} |
| `memoryTuning` | {'bool': 5094} |
| `memoryWatchPssKb` | {'int': 5094} |
| `picomPssKb` | {'int': 5094} |
| `playwrightServerPssKb` | {'int': 5094} |
| `playwrightWorkerPssKb` | {'int': 5094} |
| `sandHostPssKb` | {'int': 5094} |
| `sessionSyncPssKb` | {'int': 5094} |
| `storeFusePssKb` | {'int': 5094} |
| `supervisorPssKb` | {'int': 5094} |
| `systemdJournaldPssKb` | {'int': 5094} |
| `systemdOtherPssKb` | {'int': 5094} |
| `trustAnchorsPssKb` | {'int': 5094} |
| `uaGovernorPssKb` | {'int': 5094} |
| `unrecognizedNodeProcesses` | {'int': 5094} |
| `unrecognizedNodePssKb` | {'int': 5094} |
| `unrecognizedOtherPssKb` | {'int': 5094} |
| `webBotAuthPssKb` | {'int': 5094} |
| `websockifyPssKb` | {'int': 5094} |
| `windowRouterPssKb` | {'int': 5094} |
| `x11vncPssKb` | {'int': 5094} |
| `xfcePanelPssKb` | {'int': 5094} |
| `xfwm4PssKb` | {'int': 5094} |
| `xvfbPssKb` | {'int': 5094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
