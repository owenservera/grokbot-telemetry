# sandbox_telemetry_parse — 2027-01-01 18:48:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6582936 lines=9410
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4246 |
| `process_role_sample` | 4246 |
| `store_fuse_start` | 906 |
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
| `chromeBrowserPssKb` | {'int': 4246} |
| `chromeGpuPssKb` | {'int': 4246} |
| `chromeOtherPssKb` | {'int': 4246} |
| `chromeProcesses` | {'int': 4246} |
| `chromeProfiles` | {'int': 4246} |
| `chromeRendererMaxPssKb` | {'int': 4246} |
| `chromeRendererPssKb` | {'int': 4246} |
| `chromeRenderers` | {'int': 4246} |
| `chromeTabs` | {'int': 4246} |
| `chromeTabsProbedProfiles` | {'int': 4246} |
| `chromeUtilityPssKb` | {'int': 4246} |
| `desktopPssKb` | {'int': 4246} |
| `hostPssKb` | {'int': 4246} |
| `initMode` | {'str': 4246} |
| `kind` | {'str': 4246} |
| `memAvailableKb` | {'int': 4246} |
| `memTotalKb` | {'int': 4246} |
| `memoryTuning` | {'bool': 4246} |
| `otherPssKb` | {'int': 4246} |
| `processes` | {'int': 4246} |
| `pssFallbackProcesses` | {'int': 4246} |
| `pssShmemKb` | {'int': 4246} |
| `shmemKb` | {'int': 4246} |
| `systemdProcesses` | {'int': 4246} |
| `systemdPssKb` | {'int': 4246} |
| `tmpfsDevShmKb` | {'int': 4246} |
| `tmpfsOtherKb` | {'int': 4246} |
| `tmpfsRunKb` | {'int': 4246} |
| `tmpfsRunUserKb` | {'int': 4246} |
| `tmpfsTailnetKb` | {'int': 4246} |
| `tmpfsTotalUsedKb` | {'int': 4246} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4246} |
| `boundedLogPssKb` | {'int': 4246} |
| `boxNodeOtherPssKb` | {'int': 4246} |
| `boxSystemPssKb` | {'int': 4246} |
| `cookiePersistPssKb` | {'int': 4246} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4246} |
| `desktopOtherPssKb` | {'int': 4246} |
| `egressTunnelPssKb` | {'int': 4246} |
| `execDaemonPrimaryPssKb` | {'int': 4246} |
| `execDaemonWindowProcesses` | {'int': 4246} |
| `execDaemonWindowPssKb` | {'int': 4246} |
| `exitWatchPssKb` | {'int': 4246} |
| `kind` | {'str': 4246} |
| `memoryTuning` | {'bool': 4246} |
| `memoryWatchPssKb` | {'int': 4246} |
| `picomPssKb` | {'int': 4246} |
| `playwrightServerPssKb` | {'int': 4246} |
| `playwrightWorkerPssKb` | {'int': 4246} |
| `sandHostPssKb` | {'int': 4246} |
| `sessionSyncPssKb` | {'int': 4246} |
| `storeFusePssKb` | {'int': 4246} |
| `supervisorPssKb` | {'int': 4246} |
| `systemdJournaldPssKb` | {'int': 4246} |
| `systemdOtherPssKb` | {'int': 4246} |
| `trustAnchorsPssKb` | {'int': 4246} |
| `uaGovernorPssKb` | {'int': 4246} |
| `unrecognizedNodeProcesses` | {'int': 4246} |
| `unrecognizedNodePssKb` | {'int': 4246} |
| `unrecognizedOtherPssKb` | {'int': 4246} |
| `webBotAuthPssKb` | {'int': 4246} |
| `websockifyPssKb` | {'int': 4246} |
| `windowRouterPssKb` | {'int': 4246} |
| `x11vncPssKb` | {'int': 4246} |
| `xfcePanelPssKb` | {'int': 4246} |
| `xfwm4PssKb` | {'int': 4246} |
| `xvfbPssKb` | {'int': 4246} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 906} |
| `kind` | {'str': 906} |
| `source` | {'str': 906} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4246 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
