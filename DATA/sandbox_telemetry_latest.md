# sandbox_telemetry_parse — 2027-01-01 18:03:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6542388 lines=9349
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4220 |
| `process_role_sample` | 4220 |
| `store_fuse_start` | 897 |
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
| `chromeBrowserPssKb` | {'int': 4220} |
| `chromeGpuPssKb` | {'int': 4220} |
| `chromeOtherPssKb` | {'int': 4220} |
| `chromeProcesses` | {'int': 4220} |
| `chromeProfiles` | {'int': 4220} |
| `chromeRendererMaxPssKb` | {'int': 4220} |
| `chromeRendererPssKb` | {'int': 4220} |
| `chromeRenderers` | {'int': 4220} |
| `chromeTabs` | {'int': 4220} |
| `chromeTabsProbedProfiles` | {'int': 4220} |
| `chromeUtilityPssKb` | {'int': 4220} |
| `desktopPssKb` | {'int': 4220} |
| `hostPssKb` | {'int': 4220} |
| `initMode` | {'str': 4220} |
| `kind` | {'str': 4220} |
| `memAvailableKb` | {'int': 4220} |
| `memTotalKb` | {'int': 4220} |
| `memoryTuning` | {'bool': 4220} |
| `otherPssKb` | {'int': 4220} |
| `processes` | {'int': 4220} |
| `pssFallbackProcesses` | {'int': 4220} |
| `pssShmemKb` | {'int': 4220} |
| `shmemKb` | {'int': 4220} |
| `systemdProcesses` | {'int': 4220} |
| `systemdPssKb` | {'int': 4220} |
| `tmpfsDevShmKb` | {'int': 4220} |
| `tmpfsOtherKb` | {'int': 4220} |
| `tmpfsRunKb` | {'int': 4220} |
| `tmpfsRunUserKb` | {'int': 4220} |
| `tmpfsTailnetKb` | {'int': 4220} |
| `tmpfsTotalUsedKb` | {'int': 4220} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4220} |
| `boundedLogPssKb` | {'int': 4220} |
| `boxNodeOtherPssKb` | {'int': 4220} |
| `boxSystemPssKb` | {'int': 4220} |
| `cookiePersistPssKb` | {'int': 4220} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4220} |
| `desktopOtherPssKb` | {'int': 4220} |
| `egressTunnelPssKb` | {'int': 4220} |
| `execDaemonPrimaryPssKb` | {'int': 4220} |
| `execDaemonWindowProcesses` | {'int': 4220} |
| `execDaemonWindowPssKb` | {'int': 4220} |
| `exitWatchPssKb` | {'int': 4220} |
| `kind` | {'str': 4220} |
| `memoryTuning` | {'bool': 4220} |
| `memoryWatchPssKb` | {'int': 4220} |
| `picomPssKb` | {'int': 4220} |
| `playwrightServerPssKb` | {'int': 4220} |
| `playwrightWorkerPssKb` | {'int': 4220} |
| `sandHostPssKb` | {'int': 4220} |
| `sessionSyncPssKb` | {'int': 4220} |
| `storeFusePssKb` | {'int': 4220} |
| `supervisorPssKb` | {'int': 4220} |
| `systemdJournaldPssKb` | {'int': 4220} |
| `systemdOtherPssKb` | {'int': 4220} |
| `trustAnchorsPssKb` | {'int': 4220} |
| `uaGovernorPssKb` | {'int': 4220} |
| `unrecognizedNodeProcesses` | {'int': 4220} |
| `unrecognizedNodePssKb` | {'int': 4220} |
| `unrecognizedOtherPssKb` | {'int': 4220} |
| `webBotAuthPssKb` | {'int': 4220} |
| `websockifyPssKb` | {'int': 4220} |
| `windowRouterPssKb` | {'int': 4220} |
| `x11vncPssKb` | {'int': 4220} |
| `xfcePanelPssKb` | {'int': 4220} |
| `xfwm4PssKb` | {'int': 4220} |
| `xvfbPssKb` | {'int': 4220} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 897} |
| `kind` | {'str': 897} |
| `source` | {'str': 897} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4220 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
