# sandbox_telemetry_parse — 2027-01-02 00:19:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6927112 lines=9902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4468 |
| `process_role_sample` | 4468 |
| `store_fuse_start` | 954 |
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
| `chromeBrowserPssKb` | {'int': 4468} |
| `chromeGpuPssKb` | {'int': 4468} |
| `chromeOtherPssKb` | {'int': 4468} |
| `chromeProcesses` | {'int': 4468} |
| `chromeProfiles` | {'int': 4468} |
| `chromeRendererMaxPssKb` | {'int': 4468} |
| `chromeRendererPssKb` | {'int': 4468} |
| `chromeRenderers` | {'int': 4468} |
| `chromeTabs` | {'int': 4468} |
| `chromeTabsProbedProfiles` | {'int': 4468} |
| `chromeUtilityPssKb` | {'int': 4468} |
| `desktopPssKb` | {'int': 4468} |
| `hostPssKb` | {'int': 4468} |
| `initMode` | {'str': 4468} |
| `kind` | {'str': 4468} |
| `memAvailableKb` | {'int': 4468} |
| `memTotalKb` | {'int': 4468} |
| `memoryTuning` | {'bool': 4468} |
| `otherPssKb` | {'int': 4468} |
| `processes` | {'int': 4468} |
| `pssFallbackProcesses` | {'int': 4468} |
| `pssShmemKb` | {'int': 4468} |
| `shmemKb` | {'int': 4468} |
| `systemdProcesses` | {'int': 4468} |
| `systemdPssKb` | {'int': 4468} |
| `tmpfsDevShmKb` | {'int': 4468} |
| `tmpfsOtherKb` | {'int': 4468} |
| `tmpfsRunKb` | {'int': 4468} |
| `tmpfsRunUserKb` | {'int': 4468} |
| `tmpfsTailnetKb` | {'int': 4468} |
| `tmpfsTotalUsedKb` | {'int': 4468} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4468} |
| `boundedLogPssKb` | {'int': 4468} |
| `boxNodeOtherPssKb` | {'int': 4468} |
| `boxSystemPssKb` | {'int': 4468} |
| `cookiePersistPssKb` | {'int': 4468} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4468} |
| `desktopOtherPssKb` | {'int': 4468} |
| `egressTunnelPssKb` | {'int': 4468} |
| `execDaemonPrimaryPssKb` | {'int': 4468} |
| `execDaemonWindowProcesses` | {'int': 4468} |
| `execDaemonWindowPssKb` | {'int': 4468} |
| `exitWatchPssKb` | {'int': 4468} |
| `kind` | {'str': 4468} |
| `memoryTuning` | {'bool': 4468} |
| `memoryWatchPssKb` | {'int': 4468} |
| `picomPssKb` | {'int': 4468} |
| `playwrightServerPssKb` | {'int': 4468} |
| `playwrightWorkerPssKb` | {'int': 4468} |
| `sandHostPssKb` | {'int': 4468} |
| `sessionSyncPssKb` | {'int': 4468} |
| `storeFusePssKb` | {'int': 4468} |
| `supervisorPssKb` | {'int': 4468} |
| `systemdJournaldPssKb` | {'int': 4468} |
| `systemdOtherPssKb` | {'int': 4468} |
| `trustAnchorsPssKb` | {'int': 4468} |
| `uaGovernorPssKb` | {'int': 4468} |
| `unrecognizedNodeProcesses` | {'int': 4468} |
| `unrecognizedNodePssKb` | {'int': 4468} |
| `unrecognizedOtherPssKb` | {'int': 4468} |
| `webBotAuthPssKb` | {'int': 4468} |
| `websockifyPssKb` | {'int': 4468} |
| `windowRouterPssKb` | {'int': 4468} |
| `x11vncPssKb` | {'int': 4468} |
| `xfcePanelPssKb` | {'int': 4468} |
| `xfwm4PssKb` | {'int': 4468} |
| `xvfbPssKb` | {'int': 4468} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 954} |
| `kind` | {'str': 954} |
| `source` | {'str': 954} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4468 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
