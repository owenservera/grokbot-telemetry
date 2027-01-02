# sandbox_telemetry_parse — 2027-01-02 11:29:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7678478 lines=10968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4953 |
| `process_role_sample` | 4953 |
| `store_fuse_start` | 1050 |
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
| `chromeBrowserPssKb` | {'int': 4953} |
| `chromeGpuPssKb` | {'int': 4953} |
| `chromeOtherPssKb` | {'int': 4953} |
| `chromeProcesses` | {'int': 4953} |
| `chromeProfiles` | {'int': 4953} |
| `chromeRendererMaxPssKb` | {'int': 4953} |
| `chromeRendererPssKb` | {'int': 4953} |
| `chromeRenderers` | {'int': 4953} |
| `chromeTabs` | {'int': 4953} |
| `chromeTabsProbedProfiles` | {'int': 4953} |
| `chromeUtilityPssKb` | {'int': 4953} |
| `desktopPssKb` | {'int': 4953} |
| `hostPssKb` | {'int': 4953} |
| `initMode` | {'str': 4953} |
| `kind` | {'str': 4953} |
| `memAvailableKb` | {'int': 4953} |
| `memTotalKb` | {'int': 4953} |
| `memoryTuning` | {'bool': 4953} |
| `otherPssKb` | {'int': 4953} |
| `processes` | {'int': 4953} |
| `pssFallbackProcesses` | {'int': 4953} |
| `pssShmemKb` | {'int': 4953} |
| `shmemKb` | {'int': 4953} |
| `systemdProcesses` | {'int': 4953} |
| `systemdPssKb` | {'int': 4953} |
| `tmpfsDevShmKb` | {'int': 4953} |
| `tmpfsOtherKb` | {'int': 4953} |
| `tmpfsRunKb` | {'int': 4953} |
| `tmpfsRunUserKb` | {'int': 4953} |
| `tmpfsTailnetKb` | {'int': 4953} |
| `tmpfsTotalUsedKb` | {'int': 4953} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4953} |
| `boundedLogPssKb` | {'int': 4953} |
| `boxNodeOtherPssKb` | {'int': 4953} |
| `boxSystemPssKb` | {'int': 4953} |
| `cookiePersistPssKb` | {'int': 4953} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4953} |
| `desktopOtherPssKb` | {'int': 4953} |
| `egressTunnelPssKb` | {'int': 4953} |
| `execDaemonPrimaryPssKb` | {'int': 4953} |
| `execDaemonWindowProcesses` | {'int': 4953} |
| `execDaemonWindowPssKb` | {'int': 4953} |
| `exitWatchPssKb` | {'int': 4953} |
| `kind` | {'str': 4953} |
| `memoryTuning` | {'bool': 4953} |
| `memoryWatchPssKb` | {'int': 4953} |
| `picomPssKb` | {'int': 4953} |
| `playwrightServerPssKb` | {'int': 4953} |
| `playwrightWorkerPssKb` | {'int': 4953} |
| `sandHostPssKb` | {'int': 4953} |
| `sessionSyncPssKb` | {'int': 4953} |
| `storeFusePssKb` | {'int': 4953} |
| `supervisorPssKb` | {'int': 4953} |
| `systemdJournaldPssKb` | {'int': 4953} |
| `systemdOtherPssKb` | {'int': 4953} |
| `trustAnchorsPssKb` | {'int': 4953} |
| `uaGovernorPssKb` | {'int': 4953} |
| `unrecognizedNodeProcesses` | {'int': 4953} |
| `unrecognizedNodePssKb` | {'int': 4953} |
| `unrecognizedOtherPssKb` | {'int': 4953} |
| `webBotAuthPssKb` | {'int': 4953} |
| `websockifyPssKb` | {'int': 4953} |
| `windowRouterPssKb` | {'int': 4953} |
| `x11vncPssKb` | {'int': 4953} |
| `xfcePanelPssKb` | {'int': 4953} |
| `xfwm4PssKb` | {'int': 4953} |
| `xvfbPssKb` | {'int': 4953} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1050} |
| `kind` | {'str': 1050} |
| `source` | {'str': 1050} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4953 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
