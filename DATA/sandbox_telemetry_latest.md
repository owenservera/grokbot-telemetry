# sandbox_telemetry_parse — 2027-01-02 15:20:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7906866 lines=11299
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5100 |
| `process_role_sample` | 5100 |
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
| `chromeBrowserPssKb` | {'int': 5100} |
| `chromeGpuPssKb` | {'int': 5100} |
| `chromeOtherPssKb` | {'int': 5100} |
| `chromeProcesses` | {'int': 5100} |
| `chromeProfiles` | {'int': 5100} |
| `chromeRendererMaxPssKb` | {'int': 5100} |
| `chromeRendererPssKb` | {'int': 5100} |
| `chromeRenderers` | {'int': 5100} |
| `chromeTabs` | {'int': 5100} |
| `chromeTabsProbedProfiles` | {'int': 5100} |
| `chromeUtilityPssKb` | {'int': 5100} |
| `desktopPssKb` | {'int': 5100} |
| `hostPssKb` | {'int': 5100} |
| `initMode` | {'str': 5100} |
| `kind` | {'str': 5100} |
| `memAvailableKb` | {'int': 5100} |
| `memTotalKb` | {'int': 5100} |
| `memoryTuning` | {'bool': 5100} |
| `otherPssKb` | {'int': 5100} |
| `processes` | {'int': 5100} |
| `pssFallbackProcesses` | {'int': 5100} |
| `pssShmemKb` | {'int': 5100} |
| `shmemKb` | {'int': 5100} |
| `systemdProcesses` | {'int': 5100} |
| `systemdPssKb` | {'int': 5100} |
| `tmpfsDevShmKb` | {'int': 5100} |
| `tmpfsOtherKb` | {'int': 5100} |
| `tmpfsRunKb` | {'int': 5100} |
| `tmpfsRunUserKb` | {'int': 5100} |
| `tmpfsTailnetKb` | {'int': 5100} |
| `tmpfsTotalUsedKb` | {'int': 5100} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5100} |
| `boundedLogPssKb` | {'int': 5100} |
| `boxNodeOtherPssKb` | {'int': 5100} |
| `boxSystemPssKb` | {'int': 5100} |
| `cookiePersistPssKb` | {'int': 5100} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5100} |
| `desktopOtherPssKb` | {'int': 5100} |
| `egressTunnelPssKb` | {'int': 5100} |
| `execDaemonPrimaryPssKb` | {'int': 5100} |
| `execDaemonWindowProcesses` | {'int': 5100} |
| `execDaemonWindowPssKb` | {'int': 5100} |
| `exitWatchPssKb` | {'int': 5100} |
| `kind` | {'str': 5100} |
| `memoryTuning` | {'bool': 5100} |
| `memoryWatchPssKb` | {'int': 5100} |
| `picomPssKb` | {'int': 5100} |
| `playwrightServerPssKb` | {'int': 5100} |
| `playwrightWorkerPssKb` | {'int': 5100} |
| `sandHostPssKb` | {'int': 5100} |
| `sessionSyncPssKb` | {'int': 5100} |
| `storeFusePssKb` | {'int': 5100} |
| `supervisorPssKb` | {'int': 5100} |
| `systemdJournaldPssKb` | {'int': 5100} |
| `systemdOtherPssKb` | {'int': 5100} |
| `trustAnchorsPssKb` | {'int': 5100} |
| `uaGovernorPssKb` | {'int': 5100} |
| `unrecognizedNodeProcesses` | {'int': 5100} |
| `unrecognizedNodePssKb` | {'int': 5100} |
| `unrecognizedOtherPssKb` | {'int': 5100} |
| `webBotAuthPssKb` | {'int': 5100} |
| `websockifyPssKb` | {'int': 5100} |
| `windowRouterPssKb` | {'int': 5100} |
| `x11vncPssKb` | {'int': 5100} |
| `xfcePanelPssKb` | {'int': 5100} |
| `xfwm4PssKb` | {'int': 5100} |
| `xvfbPssKb` | {'int': 5100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5100 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
