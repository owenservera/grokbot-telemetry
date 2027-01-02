# sandbox_telemetry_parse — 2027-01-02 07:13:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7390403 lines=10560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4767 |
| `process_role_sample` | 4767 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4767} |
| `chromeGpuPssKb` | {'int': 4767} |
| `chromeOtherPssKb` | {'int': 4767} |
| `chromeProcesses` | {'int': 4767} |
| `chromeProfiles` | {'int': 4767} |
| `chromeRendererMaxPssKb` | {'int': 4767} |
| `chromeRendererPssKb` | {'int': 4767} |
| `chromeRenderers` | {'int': 4767} |
| `chromeTabs` | {'int': 4767} |
| `chromeTabsProbedProfiles` | {'int': 4767} |
| `chromeUtilityPssKb` | {'int': 4767} |
| `desktopPssKb` | {'int': 4767} |
| `hostPssKb` | {'int': 4767} |
| `initMode` | {'str': 4767} |
| `kind` | {'str': 4767} |
| `memAvailableKb` | {'int': 4767} |
| `memTotalKb` | {'int': 4767} |
| `memoryTuning` | {'bool': 4767} |
| `otherPssKb` | {'int': 4767} |
| `processes` | {'int': 4767} |
| `pssFallbackProcesses` | {'int': 4767} |
| `pssShmemKb` | {'int': 4767} |
| `shmemKb` | {'int': 4767} |
| `systemdProcesses` | {'int': 4767} |
| `systemdPssKb` | {'int': 4767} |
| `tmpfsDevShmKb` | {'int': 4767} |
| `tmpfsOtherKb` | {'int': 4767} |
| `tmpfsRunKb` | {'int': 4767} |
| `tmpfsRunUserKb` | {'int': 4767} |
| `tmpfsTailnetKb` | {'int': 4767} |
| `tmpfsTotalUsedKb` | {'int': 4767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4767} |
| `boundedLogPssKb` | {'int': 4767} |
| `boxNodeOtherPssKb` | {'int': 4767} |
| `boxSystemPssKb` | {'int': 4767} |
| `cookiePersistPssKb` | {'int': 4767} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4767} |
| `desktopOtherPssKb` | {'int': 4767} |
| `egressTunnelPssKb` | {'int': 4767} |
| `execDaemonPrimaryPssKb` | {'int': 4767} |
| `execDaemonWindowProcesses` | {'int': 4767} |
| `execDaemonWindowPssKb` | {'int': 4767} |
| `exitWatchPssKb` | {'int': 4767} |
| `kind` | {'str': 4767} |
| `memoryTuning` | {'bool': 4767} |
| `memoryWatchPssKb` | {'int': 4767} |
| `picomPssKb` | {'int': 4767} |
| `playwrightServerPssKb` | {'int': 4767} |
| `playwrightWorkerPssKb` | {'int': 4767} |
| `sandHostPssKb` | {'int': 4767} |
| `sessionSyncPssKb` | {'int': 4767} |
| `storeFusePssKb` | {'int': 4767} |
| `supervisorPssKb` | {'int': 4767} |
| `systemdJournaldPssKb` | {'int': 4767} |
| `systemdOtherPssKb` | {'int': 4767} |
| `trustAnchorsPssKb` | {'int': 4767} |
| `uaGovernorPssKb` | {'int': 4767} |
| `unrecognizedNodeProcesses` | {'int': 4767} |
| `unrecognizedNodePssKb` | {'int': 4767} |
| `unrecognizedOtherPssKb` | {'int': 4767} |
| `webBotAuthPssKb` | {'int': 4767} |
| `websockifyPssKb` | {'int': 4767} |
| `windowRouterPssKb` | {'int': 4767} |
| `x11vncPssKb` | {'int': 4767} |
| `xfcePanelPssKb` | {'int': 4767} |
| `xfwm4PssKb` | {'int': 4767} |
| `xvfbPssKb` | {'int': 4767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
