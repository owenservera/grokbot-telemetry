# sandbox_telemetry_parse — 2027-01-02 08:33:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7477145 lines=10683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4823 |
| `process_role_sample` | 4823 |
| `store_fuse_start` | 1025 |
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
| `chromeBrowserPssKb` | {'int': 4823} |
| `chromeGpuPssKb` | {'int': 4823} |
| `chromeOtherPssKb` | {'int': 4823} |
| `chromeProcesses` | {'int': 4823} |
| `chromeProfiles` | {'int': 4823} |
| `chromeRendererMaxPssKb` | {'int': 4823} |
| `chromeRendererPssKb` | {'int': 4823} |
| `chromeRenderers` | {'int': 4823} |
| `chromeTabs` | {'int': 4823} |
| `chromeTabsProbedProfiles` | {'int': 4823} |
| `chromeUtilityPssKb` | {'int': 4823} |
| `desktopPssKb` | {'int': 4823} |
| `hostPssKb` | {'int': 4823} |
| `initMode` | {'str': 4823} |
| `kind` | {'str': 4823} |
| `memAvailableKb` | {'int': 4823} |
| `memTotalKb` | {'int': 4823} |
| `memoryTuning` | {'bool': 4823} |
| `otherPssKb` | {'int': 4823} |
| `processes` | {'int': 4823} |
| `pssFallbackProcesses` | {'int': 4823} |
| `pssShmemKb` | {'int': 4823} |
| `shmemKb` | {'int': 4823} |
| `systemdProcesses` | {'int': 4823} |
| `systemdPssKb` | {'int': 4823} |
| `tmpfsDevShmKb` | {'int': 4823} |
| `tmpfsOtherKb` | {'int': 4823} |
| `tmpfsRunKb` | {'int': 4823} |
| `tmpfsRunUserKb` | {'int': 4823} |
| `tmpfsTailnetKb` | {'int': 4823} |
| `tmpfsTotalUsedKb` | {'int': 4823} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4823} |
| `boundedLogPssKb` | {'int': 4823} |
| `boxNodeOtherPssKb` | {'int': 4823} |
| `boxSystemPssKb` | {'int': 4823} |
| `cookiePersistPssKb` | {'int': 4823} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4823} |
| `desktopOtherPssKb` | {'int': 4823} |
| `egressTunnelPssKb` | {'int': 4823} |
| `execDaemonPrimaryPssKb` | {'int': 4823} |
| `execDaemonWindowProcesses` | {'int': 4823} |
| `execDaemonWindowPssKb` | {'int': 4823} |
| `exitWatchPssKb` | {'int': 4823} |
| `kind` | {'str': 4823} |
| `memoryTuning` | {'bool': 4823} |
| `memoryWatchPssKb` | {'int': 4823} |
| `picomPssKb` | {'int': 4823} |
| `playwrightServerPssKb` | {'int': 4823} |
| `playwrightWorkerPssKb` | {'int': 4823} |
| `sandHostPssKb` | {'int': 4823} |
| `sessionSyncPssKb` | {'int': 4823} |
| `storeFusePssKb` | {'int': 4823} |
| `supervisorPssKb` | {'int': 4823} |
| `systemdJournaldPssKb` | {'int': 4823} |
| `systemdOtherPssKb` | {'int': 4823} |
| `trustAnchorsPssKb` | {'int': 4823} |
| `uaGovernorPssKb` | {'int': 4823} |
| `unrecognizedNodeProcesses` | {'int': 4823} |
| `unrecognizedNodePssKb` | {'int': 4823} |
| `unrecognizedOtherPssKb` | {'int': 4823} |
| `webBotAuthPssKb` | {'int': 4823} |
| `websockifyPssKb` | {'int': 4823} |
| `windowRouterPssKb` | {'int': 4823} |
| `x11vncPssKb` | {'int': 4823} |
| `xfcePanelPssKb` | {'int': 4823} |
| `xfwm4PssKb` | {'int': 4823} |
| `xvfbPssKb` | {'int': 4823} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1025} |
| `kind` | {'str': 1025} |
| `source` | {'str': 1025} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4823 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
