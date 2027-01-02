# sandbox_telemetry_parse — 2027-01-02 02:38:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7100228 lines=10143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4580 |
| `process_role_sample` | 4580 |
| `store_fuse_start` | 971 |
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
| `chromeBrowserPssKb` | {'int': 4580} |
| `chromeGpuPssKb` | {'int': 4580} |
| `chromeOtherPssKb` | {'int': 4580} |
| `chromeProcesses` | {'int': 4580} |
| `chromeProfiles` | {'int': 4580} |
| `chromeRendererMaxPssKb` | {'int': 4580} |
| `chromeRendererPssKb` | {'int': 4580} |
| `chromeRenderers` | {'int': 4580} |
| `chromeTabs` | {'int': 4580} |
| `chromeTabsProbedProfiles` | {'int': 4580} |
| `chromeUtilityPssKb` | {'int': 4580} |
| `desktopPssKb` | {'int': 4580} |
| `hostPssKb` | {'int': 4580} |
| `initMode` | {'str': 4580} |
| `kind` | {'str': 4580} |
| `memAvailableKb` | {'int': 4580} |
| `memTotalKb` | {'int': 4580} |
| `memoryTuning` | {'bool': 4580} |
| `otherPssKb` | {'int': 4580} |
| `processes` | {'int': 4580} |
| `pssFallbackProcesses` | {'int': 4580} |
| `pssShmemKb` | {'int': 4580} |
| `shmemKb` | {'int': 4580} |
| `systemdProcesses` | {'int': 4580} |
| `systemdPssKb` | {'int': 4580} |
| `tmpfsDevShmKb` | {'int': 4580} |
| `tmpfsOtherKb` | {'int': 4580} |
| `tmpfsRunKb` | {'int': 4580} |
| `tmpfsRunUserKb` | {'int': 4580} |
| `tmpfsTailnetKb` | {'int': 4580} |
| `tmpfsTotalUsedKb` | {'int': 4580} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4580} |
| `boundedLogPssKb` | {'int': 4580} |
| `boxNodeOtherPssKb` | {'int': 4580} |
| `boxSystemPssKb` | {'int': 4580} |
| `cookiePersistPssKb` | {'int': 4580} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4580} |
| `desktopOtherPssKb` | {'int': 4580} |
| `egressTunnelPssKb` | {'int': 4580} |
| `execDaemonPrimaryPssKb` | {'int': 4580} |
| `execDaemonWindowProcesses` | {'int': 4580} |
| `execDaemonWindowPssKb` | {'int': 4580} |
| `exitWatchPssKb` | {'int': 4580} |
| `kind` | {'str': 4580} |
| `memoryTuning` | {'bool': 4580} |
| `memoryWatchPssKb` | {'int': 4580} |
| `picomPssKb` | {'int': 4580} |
| `playwrightServerPssKb` | {'int': 4580} |
| `playwrightWorkerPssKb` | {'int': 4580} |
| `sandHostPssKb` | {'int': 4580} |
| `sessionSyncPssKb` | {'int': 4580} |
| `storeFusePssKb` | {'int': 4580} |
| `supervisorPssKb` | {'int': 4580} |
| `systemdJournaldPssKb` | {'int': 4580} |
| `systemdOtherPssKb` | {'int': 4580} |
| `trustAnchorsPssKb` | {'int': 4580} |
| `uaGovernorPssKb` | {'int': 4580} |
| `unrecognizedNodeProcesses` | {'int': 4580} |
| `unrecognizedNodePssKb` | {'int': 4580} |
| `unrecognizedOtherPssKb` | {'int': 4580} |
| `webBotAuthPssKb` | {'int': 4580} |
| `websockifyPssKb` | {'int': 4580} |
| `windowRouterPssKb` | {'int': 4580} |
| `x11vncPssKb` | {'int': 4580} |
| `xfcePanelPssKb` | {'int': 4580} |
| `xfwm4PssKb` | {'int': 4580} |
| `xvfbPssKb` | {'int': 4580} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 971} |
| `kind` | {'str': 971} |
| `source` | {'str': 971} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4580 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
