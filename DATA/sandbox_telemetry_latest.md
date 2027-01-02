# sandbox_telemetry_parse — 2027-01-02 03:23:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7142161 lines=10204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4607 |
| `process_role_sample` | 4607 |
| `store_fuse_start` | 978 |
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
| `chromeBrowserPssKb` | {'int': 4607} |
| `chromeGpuPssKb` | {'int': 4607} |
| `chromeOtherPssKb` | {'int': 4607} |
| `chromeProcesses` | {'int': 4607} |
| `chromeProfiles` | {'int': 4607} |
| `chromeRendererMaxPssKb` | {'int': 4607} |
| `chromeRendererPssKb` | {'int': 4607} |
| `chromeRenderers` | {'int': 4607} |
| `chromeTabs` | {'int': 4607} |
| `chromeTabsProbedProfiles` | {'int': 4607} |
| `chromeUtilityPssKb` | {'int': 4607} |
| `desktopPssKb` | {'int': 4607} |
| `hostPssKb` | {'int': 4607} |
| `initMode` | {'str': 4607} |
| `kind` | {'str': 4607} |
| `memAvailableKb` | {'int': 4607} |
| `memTotalKb` | {'int': 4607} |
| `memoryTuning` | {'bool': 4607} |
| `otherPssKb` | {'int': 4607} |
| `processes` | {'int': 4607} |
| `pssFallbackProcesses` | {'int': 4607} |
| `pssShmemKb` | {'int': 4607} |
| `shmemKb` | {'int': 4607} |
| `systemdProcesses` | {'int': 4607} |
| `systemdPssKb` | {'int': 4607} |
| `tmpfsDevShmKb` | {'int': 4607} |
| `tmpfsOtherKb` | {'int': 4607} |
| `tmpfsRunKb` | {'int': 4607} |
| `tmpfsRunUserKb` | {'int': 4607} |
| `tmpfsTailnetKb` | {'int': 4607} |
| `tmpfsTotalUsedKb` | {'int': 4607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4607} |
| `boundedLogPssKb` | {'int': 4607} |
| `boxNodeOtherPssKb` | {'int': 4607} |
| `boxSystemPssKb` | {'int': 4607} |
| `cookiePersistPssKb` | {'int': 4607} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4607} |
| `desktopOtherPssKb` | {'int': 4607} |
| `egressTunnelPssKb` | {'int': 4607} |
| `execDaemonPrimaryPssKb` | {'int': 4607} |
| `execDaemonWindowProcesses` | {'int': 4607} |
| `execDaemonWindowPssKb` | {'int': 4607} |
| `exitWatchPssKb` | {'int': 4607} |
| `kind` | {'str': 4607} |
| `memoryTuning` | {'bool': 4607} |
| `memoryWatchPssKb` | {'int': 4607} |
| `picomPssKb` | {'int': 4607} |
| `playwrightServerPssKb` | {'int': 4607} |
| `playwrightWorkerPssKb` | {'int': 4607} |
| `sandHostPssKb` | {'int': 4607} |
| `sessionSyncPssKb` | {'int': 4607} |
| `storeFusePssKb` | {'int': 4607} |
| `supervisorPssKb` | {'int': 4607} |
| `systemdJournaldPssKb` | {'int': 4607} |
| `systemdOtherPssKb` | {'int': 4607} |
| `trustAnchorsPssKb` | {'int': 4607} |
| `uaGovernorPssKb` | {'int': 4607} |
| `unrecognizedNodeProcesses` | {'int': 4607} |
| `unrecognizedNodePssKb` | {'int': 4607} |
| `unrecognizedOtherPssKb` | {'int': 4607} |
| `webBotAuthPssKb` | {'int': 4607} |
| `websockifyPssKb` | {'int': 4607} |
| `windowRouterPssKb` | {'int': 4607} |
| `x11vncPssKb` | {'int': 4607} |
| `xfcePanelPssKb` | {'int': 4607} |
| `xfwm4PssKb` | {'int': 4607} |
| `xvfbPssKb` | {'int': 4607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 978} |
| `kind` | {'str': 978} |
| `source` | {'str': 978} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
