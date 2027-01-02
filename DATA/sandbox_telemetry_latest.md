# sandbox_telemetry_parse — 2027-01-02 08:39:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7483351 lines=10692
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4827 |
| `process_role_sample` | 4827 |
| `store_fuse_start` | 1026 |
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
| `chromeBrowserPssKb` | {'int': 4827} |
| `chromeGpuPssKb` | {'int': 4827} |
| `chromeOtherPssKb` | {'int': 4827} |
| `chromeProcesses` | {'int': 4827} |
| `chromeProfiles` | {'int': 4827} |
| `chromeRendererMaxPssKb` | {'int': 4827} |
| `chromeRendererPssKb` | {'int': 4827} |
| `chromeRenderers` | {'int': 4827} |
| `chromeTabs` | {'int': 4827} |
| `chromeTabsProbedProfiles` | {'int': 4827} |
| `chromeUtilityPssKb` | {'int': 4827} |
| `desktopPssKb` | {'int': 4827} |
| `hostPssKb` | {'int': 4827} |
| `initMode` | {'str': 4827} |
| `kind` | {'str': 4827} |
| `memAvailableKb` | {'int': 4827} |
| `memTotalKb` | {'int': 4827} |
| `memoryTuning` | {'bool': 4827} |
| `otherPssKb` | {'int': 4827} |
| `processes` | {'int': 4827} |
| `pssFallbackProcesses` | {'int': 4827} |
| `pssShmemKb` | {'int': 4827} |
| `shmemKb` | {'int': 4827} |
| `systemdProcesses` | {'int': 4827} |
| `systemdPssKb` | {'int': 4827} |
| `tmpfsDevShmKb` | {'int': 4827} |
| `tmpfsOtherKb` | {'int': 4827} |
| `tmpfsRunKb` | {'int': 4827} |
| `tmpfsRunUserKb` | {'int': 4827} |
| `tmpfsTailnetKb` | {'int': 4827} |
| `tmpfsTotalUsedKb` | {'int': 4827} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4827} |
| `boundedLogPssKb` | {'int': 4827} |
| `boxNodeOtherPssKb` | {'int': 4827} |
| `boxSystemPssKb` | {'int': 4827} |
| `cookiePersistPssKb` | {'int': 4827} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4827} |
| `desktopOtherPssKb` | {'int': 4827} |
| `egressTunnelPssKb` | {'int': 4827} |
| `execDaemonPrimaryPssKb` | {'int': 4827} |
| `execDaemonWindowProcesses` | {'int': 4827} |
| `execDaemonWindowPssKb` | {'int': 4827} |
| `exitWatchPssKb` | {'int': 4827} |
| `kind` | {'str': 4827} |
| `memoryTuning` | {'bool': 4827} |
| `memoryWatchPssKb` | {'int': 4827} |
| `picomPssKb` | {'int': 4827} |
| `playwrightServerPssKb` | {'int': 4827} |
| `playwrightWorkerPssKb` | {'int': 4827} |
| `sandHostPssKb` | {'int': 4827} |
| `sessionSyncPssKb` | {'int': 4827} |
| `storeFusePssKb` | {'int': 4827} |
| `supervisorPssKb` | {'int': 4827} |
| `systemdJournaldPssKb` | {'int': 4827} |
| `systemdOtherPssKb` | {'int': 4827} |
| `trustAnchorsPssKb` | {'int': 4827} |
| `uaGovernorPssKb` | {'int': 4827} |
| `unrecognizedNodeProcesses` | {'int': 4827} |
| `unrecognizedNodePssKb` | {'int': 4827} |
| `unrecognizedOtherPssKb` | {'int': 4827} |
| `webBotAuthPssKb` | {'int': 4827} |
| `websockifyPssKb` | {'int': 4827} |
| `windowRouterPssKb` | {'int': 4827} |
| `x11vncPssKb` | {'int': 4827} |
| `xfcePanelPssKb` | {'int': 4827} |
| `xfwm4PssKb` | {'int': 4827} |
| `xvfbPssKb` | {'int': 4827} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1026} |
| `kind` | {'str': 1026} |
| `source` | {'str': 1026} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4827 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
