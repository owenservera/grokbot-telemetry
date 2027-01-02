# sandbox_telemetry_parse — 2027-01-02 16:29:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8000941 lines=11427
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5161 |
| `process_role_sample` | 5161 |
| `store_fuse_start` | 1093 |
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
| `chromeBrowserPssKb` | {'int': 5161} |
| `chromeGpuPssKb` | {'int': 5161} |
| `chromeOtherPssKb` | {'int': 5161} |
| `chromeProcesses` | {'int': 5161} |
| `chromeProfiles` | {'int': 5161} |
| `chromeRendererMaxPssKb` | {'int': 5161} |
| `chromeRendererPssKb` | {'int': 5161} |
| `chromeRenderers` | {'int': 5161} |
| `chromeTabs` | {'int': 5161} |
| `chromeTabsProbedProfiles` | {'int': 5161} |
| `chromeUtilityPssKb` | {'int': 5161} |
| `desktopPssKb` | {'int': 5161} |
| `hostPssKb` | {'int': 5161} |
| `initMode` | {'str': 5161} |
| `kind` | {'str': 5161} |
| `memAvailableKb` | {'int': 5161} |
| `memTotalKb` | {'int': 5161} |
| `memoryTuning` | {'bool': 5161} |
| `otherPssKb` | {'int': 5161} |
| `processes` | {'int': 5161} |
| `pssFallbackProcesses` | {'int': 5161} |
| `pssShmemKb` | {'int': 5161} |
| `shmemKb` | {'int': 5161} |
| `systemdProcesses` | {'int': 5161} |
| `systemdPssKb` | {'int': 5161} |
| `tmpfsDevShmKb` | {'int': 5161} |
| `tmpfsOtherKb` | {'int': 5161} |
| `tmpfsRunKb` | {'int': 5161} |
| `tmpfsRunUserKb` | {'int': 5161} |
| `tmpfsTailnetKb` | {'int': 5161} |
| `tmpfsTotalUsedKb` | {'int': 5161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5161} |
| `boundedLogPssKb` | {'int': 5161} |
| `boxNodeOtherPssKb` | {'int': 5161} |
| `boxSystemPssKb` | {'int': 5161} |
| `cookiePersistPssKb` | {'int': 5161} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5161} |
| `desktopOtherPssKb` | {'int': 5161} |
| `egressTunnelPssKb` | {'int': 5161} |
| `execDaemonPrimaryPssKb` | {'int': 5161} |
| `execDaemonWindowProcesses` | {'int': 5161} |
| `execDaemonWindowPssKb` | {'int': 5161} |
| `exitWatchPssKb` | {'int': 5161} |
| `kind` | {'str': 5161} |
| `memoryTuning` | {'bool': 5161} |
| `memoryWatchPssKb` | {'int': 5161} |
| `picomPssKb` | {'int': 5161} |
| `playwrightServerPssKb` | {'int': 5161} |
| `playwrightWorkerPssKb` | {'int': 5161} |
| `sandHostPssKb` | {'int': 5161} |
| `sessionSyncPssKb` | {'int': 5161} |
| `storeFusePssKb` | {'int': 5161} |
| `supervisorPssKb` | {'int': 5161} |
| `systemdJournaldPssKb` | {'int': 5161} |
| `systemdOtherPssKb` | {'int': 5161} |
| `trustAnchorsPssKb` | {'int': 5161} |
| `uaGovernorPssKb` | {'int': 5161} |
| `unrecognizedNodeProcesses` | {'int': 5161} |
| `unrecognizedNodePssKb` | {'int': 5161} |
| `unrecognizedOtherPssKb` | {'int': 5161} |
| `webBotAuthPssKb` | {'int': 5161} |
| `websockifyPssKb` | {'int': 5161} |
| `windowRouterPssKb` | {'int': 5161} |
| `x11vncPssKb` | {'int': 5161} |
| `xfcePanelPssKb` | {'int': 5161} |
| `xfwm4PssKb` | {'int': 5161} |
| `xvfbPssKb` | {'int': 5161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1093} |
| `kind` | {'str': 1093} |
| `source` | {'str': 1093} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
