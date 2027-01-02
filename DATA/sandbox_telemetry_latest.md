# sandbox_telemetry_parse — 2027-01-02 15:24:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7913006 lines=11307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5104 |
| `process_role_sample` | 5104 |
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
| `chromeBrowserPssKb` | {'int': 5104} |
| `chromeGpuPssKb` | {'int': 5104} |
| `chromeOtherPssKb` | {'int': 5104} |
| `chromeProcesses` | {'int': 5104} |
| `chromeProfiles` | {'int': 5104} |
| `chromeRendererMaxPssKb` | {'int': 5104} |
| `chromeRendererPssKb` | {'int': 5104} |
| `chromeRenderers` | {'int': 5104} |
| `chromeTabs` | {'int': 5104} |
| `chromeTabsProbedProfiles` | {'int': 5104} |
| `chromeUtilityPssKb` | {'int': 5104} |
| `desktopPssKb` | {'int': 5104} |
| `hostPssKb` | {'int': 5104} |
| `initMode` | {'str': 5104} |
| `kind` | {'str': 5104} |
| `memAvailableKb` | {'int': 5104} |
| `memTotalKb` | {'int': 5104} |
| `memoryTuning` | {'bool': 5104} |
| `otherPssKb` | {'int': 5104} |
| `processes` | {'int': 5104} |
| `pssFallbackProcesses` | {'int': 5104} |
| `pssShmemKb` | {'int': 5104} |
| `shmemKb` | {'int': 5104} |
| `systemdProcesses` | {'int': 5104} |
| `systemdPssKb` | {'int': 5104} |
| `tmpfsDevShmKb` | {'int': 5104} |
| `tmpfsOtherKb` | {'int': 5104} |
| `tmpfsRunKb` | {'int': 5104} |
| `tmpfsRunUserKb` | {'int': 5104} |
| `tmpfsTailnetKb` | {'int': 5104} |
| `tmpfsTotalUsedKb` | {'int': 5104} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5104} |
| `boundedLogPssKb` | {'int': 5104} |
| `boxNodeOtherPssKb` | {'int': 5104} |
| `boxSystemPssKb` | {'int': 5104} |
| `cookiePersistPssKb` | {'int': 5104} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5104} |
| `desktopOtherPssKb` | {'int': 5104} |
| `egressTunnelPssKb` | {'int': 5104} |
| `execDaemonPrimaryPssKb` | {'int': 5104} |
| `execDaemonWindowProcesses` | {'int': 5104} |
| `execDaemonWindowPssKb` | {'int': 5104} |
| `exitWatchPssKb` | {'int': 5104} |
| `kind` | {'str': 5104} |
| `memoryTuning` | {'bool': 5104} |
| `memoryWatchPssKb` | {'int': 5104} |
| `picomPssKb` | {'int': 5104} |
| `playwrightServerPssKb` | {'int': 5104} |
| `playwrightWorkerPssKb` | {'int': 5104} |
| `sandHostPssKb` | {'int': 5104} |
| `sessionSyncPssKb` | {'int': 5104} |
| `storeFusePssKb` | {'int': 5104} |
| `supervisorPssKb` | {'int': 5104} |
| `systemdJournaldPssKb` | {'int': 5104} |
| `systemdOtherPssKb` | {'int': 5104} |
| `trustAnchorsPssKb` | {'int': 5104} |
| `uaGovernorPssKb` | {'int': 5104} |
| `unrecognizedNodeProcesses` | {'int': 5104} |
| `unrecognizedNodePssKb` | {'int': 5104} |
| `unrecognizedOtherPssKb` | {'int': 5104} |
| `webBotAuthPssKb` | {'int': 5104} |
| `websockifyPssKb` | {'int': 5104} |
| `windowRouterPssKb` | {'int': 5104} |
| `x11vncPssKb` | {'int': 5104} |
| `xfcePanelPssKb` | {'int': 5104} |
| `xfwm4PssKb` | {'int': 5104} |
| `xvfbPssKb` | {'int': 5104} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5104 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
