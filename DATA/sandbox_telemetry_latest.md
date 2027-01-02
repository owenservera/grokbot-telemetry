# sandbox_telemetry_parse — 2027-01-02 07:54:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7433822 lines=10622
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4795 |
| `process_role_sample` | 4795 |
| `store_fuse_start` | 1020 |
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
| `chromeBrowserPssKb` | {'int': 4795} |
| `chromeGpuPssKb` | {'int': 4795} |
| `chromeOtherPssKb` | {'int': 4795} |
| `chromeProcesses` | {'int': 4795} |
| `chromeProfiles` | {'int': 4795} |
| `chromeRendererMaxPssKb` | {'int': 4795} |
| `chromeRendererPssKb` | {'int': 4795} |
| `chromeRenderers` | {'int': 4795} |
| `chromeTabs` | {'int': 4795} |
| `chromeTabsProbedProfiles` | {'int': 4795} |
| `chromeUtilityPssKb` | {'int': 4795} |
| `desktopPssKb` | {'int': 4795} |
| `hostPssKb` | {'int': 4795} |
| `initMode` | {'str': 4795} |
| `kind` | {'str': 4795} |
| `memAvailableKb` | {'int': 4795} |
| `memTotalKb` | {'int': 4795} |
| `memoryTuning` | {'bool': 4795} |
| `otherPssKb` | {'int': 4795} |
| `processes` | {'int': 4795} |
| `pssFallbackProcesses` | {'int': 4795} |
| `pssShmemKb` | {'int': 4795} |
| `shmemKb` | {'int': 4795} |
| `systemdProcesses` | {'int': 4795} |
| `systemdPssKb` | {'int': 4795} |
| `tmpfsDevShmKb` | {'int': 4795} |
| `tmpfsOtherKb` | {'int': 4795} |
| `tmpfsRunKb` | {'int': 4795} |
| `tmpfsRunUserKb` | {'int': 4795} |
| `tmpfsTailnetKb` | {'int': 4795} |
| `tmpfsTotalUsedKb` | {'int': 4795} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4795} |
| `boundedLogPssKb` | {'int': 4795} |
| `boxNodeOtherPssKb` | {'int': 4795} |
| `boxSystemPssKb` | {'int': 4795} |
| `cookiePersistPssKb` | {'int': 4795} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4795} |
| `desktopOtherPssKb` | {'int': 4795} |
| `egressTunnelPssKb` | {'int': 4795} |
| `execDaemonPrimaryPssKb` | {'int': 4795} |
| `execDaemonWindowProcesses` | {'int': 4795} |
| `execDaemonWindowPssKb` | {'int': 4795} |
| `exitWatchPssKb` | {'int': 4795} |
| `kind` | {'str': 4795} |
| `memoryTuning` | {'bool': 4795} |
| `memoryWatchPssKb` | {'int': 4795} |
| `picomPssKb` | {'int': 4795} |
| `playwrightServerPssKb` | {'int': 4795} |
| `playwrightWorkerPssKb` | {'int': 4795} |
| `sandHostPssKb` | {'int': 4795} |
| `sessionSyncPssKb` | {'int': 4795} |
| `storeFusePssKb` | {'int': 4795} |
| `supervisorPssKb` | {'int': 4795} |
| `systemdJournaldPssKb` | {'int': 4795} |
| `systemdOtherPssKb` | {'int': 4795} |
| `trustAnchorsPssKb` | {'int': 4795} |
| `uaGovernorPssKb` | {'int': 4795} |
| `unrecognizedNodeProcesses` | {'int': 4795} |
| `unrecognizedNodePssKb` | {'int': 4795} |
| `unrecognizedOtherPssKb` | {'int': 4795} |
| `webBotAuthPssKb` | {'int': 4795} |
| `websockifyPssKb` | {'int': 4795} |
| `windowRouterPssKb` | {'int': 4795} |
| `x11vncPssKb` | {'int': 4795} |
| `xfcePanelPssKb` | {'int': 4795} |
| `xfwm4PssKb` | {'int': 4795} |
| `xvfbPssKb` | {'int': 4795} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1020} |
| `kind` | {'str': 1020} |
| `source` | {'str': 1020} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4795 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
