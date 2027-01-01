# sandbox_telemetry_parse — 2027-01-02 00:29:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6938006 lines=9918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4475 |
| `process_role_sample` | 4475 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4475} |
| `chromeGpuPssKb` | {'int': 4475} |
| `chromeOtherPssKb` | {'int': 4475} |
| `chromeProcesses` | {'int': 4475} |
| `chromeProfiles` | {'int': 4475} |
| `chromeRendererMaxPssKb` | {'int': 4475} |
| `chromeRendererPssKb` | {'int': 4475} |
| `chromeRenderers` | {'int': 4475} |
| `chromeTabs` | {'int': 4475} |
| `chromeTabsProbedProfiles` | {'int': 4475} |
| `chromeUtilityPssKb` | {'int': 4475} |
| `desktopPssKb` | {'int': 4475} |
| `hostPssKb` | {'int': 4475} |
| `initMode` | {'str': 4475} |
| `kind` | {'str': 4475} |
| `memAvailableKb` | {'int': 4475} |
| `memTotalKb` | {'int': 4475} |
| `memoryTuning` | {'bool': 4475} |
| `otherPssKb` | {'int': 4475} |
| `processes` | {'int': 4475} |
| `pssFallbackProcesses` | {'int': 4475} |
| `pssShmemKb` | {'int': 4475} |
| `shmemKb` | {'int': 4475} |
| `systemdProcesses` | {'int': 4475} |
| `systemdPssKb` | {'int': 4475} |
| `tmpfsDevShmKb` | {'int': 4475} |
| `tmpfsOtherKb` | {'int': 4475} |
| `tmpfsRunKb` | {'int': 4475} |
| `tmpfsRunUserKb` | {'int': 4475} |
| `tmpfsTailnetKb` | {'int': 4475} |
| `tmpfsTotalUsedKb` | {'int': 4475} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4475} |
| `boundedLogPssKb` | {'int': 4475} |
| `boxNodeOtherPssKb` | {'int': 4475} |
| `boxSystemPssKb` | {'int': 4475} |
| `cookiePersistPssKb` | {'int': 4475} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4475} |
| `desktopOtherPssKb` | {'int': 4475} |
| `egressTunnelPssKb` | {'int': 4475} |
| `execDaemonPrimaryPssKb` | {'int': 4475} |
| `execDaemonWindowProcesses` | {'int': 4475} |
| `execDaemonWindowPssKb` | {'int': 4475} |
| `exitWatchPssKb` | {'int': 4475} |
| `kind` | {'str': 4475} |
| `memoryTuning` | {'bool': 4475} |
| `memoryWatchPssKb` | {'int': 4475} |
| `picomPssKb` | {'int': 4475} |
| `playwrightServerPssKb` | {'int': 4475} |
| `playwrightWorkerPssKb` | {'int': 4475} |
| `sandHostPssKb` | {'int': 4475} |
| `sessionSyncPssKb` | {'int': 4475} |
| `storeFusePssKb` | {'int': 4475} |
| `supervisorPssKb` | {'int': 4475} |
| `systemdJournaldPssKb` | {'int': 4475} |
| `systemdOtherPssKb` | {'int': 4475} |
| `trustAnchorsPssKb` | {'int': 4475} |
| `uaGovernorPssKb` | {'int': 4475} |
| `unrecognizedNodeProcesses` | {'int': 4475} |
| `unrecognizedNodePssKb` | {'int': 4475} |
| `unrecognizedOtherPssKb` | {'int': 4475} |
| `webBotAuthPssKb` | {'int': 4475} |
| `websockifyPssKb` | {'int': 4475} |
| `windowRouterPssKb` | {'int': 4475} |
| `x11vncPssKb` | {'int': 4475} |
| `xfcePanelPssKb` | {'int': 4475} |
| `xfwm4PssKb` | {'int': 4475} |
| `xvfbPssKb` | {'int': 4475} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4475 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
