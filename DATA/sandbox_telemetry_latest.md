# sandbox_telemetry_parse — 2027-01-02 16:59:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8044239 lines=11487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5189 |
| `process_role_sample` | 5189 |
| `store_fuse_start` | 1095 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5189} |
| `chromeGpuPssKb` | {'int': 5189} |
| `chromeOtherPssKb` | {'int': 5189} |
| `chromeProcesses` | {'int': 5189} |
| `chromeProfiles` | {'int': 5189} |
| `chromeRendererMaxPssKb` | {'int': 5189} |
| `chromeRendererPssKb` | {'int': 5189} |
| `chromeRenderers` | {'int': 5189} |
| `chromeTabs` | {'int': 5189} |
| `chromeTabsProbedProfiles` | {'int': 5189} |
| `chromeUtilityPssKb` | {'int': 5189} |
| `desktopPssKb` | {'int': 5189} |
| `hostPssKb` | {'int': 5189} |
| `initMode` | {'str': 5189} |
| `kind` | {'str': 5189} |
| `memAvailableKb` | {'int': 5189} |
| `memTotalKb` | {'int': 5189} |
| `memoryTuning` | {'bool': 5189} |
| `otherPssKb` | {'int': 5189} |
| `processes` | {'int': 5189} |
| `pssFallbackProcesses` | {'int': 5189} |
| `pssShmemKb` | {'int': 5189} |
| `shmemKb` | {'int': 5189} |
| `systemdProcesses` | {'int': 5189} |
| `systemdPssKb` | {'int': 5189} |
| `tmpfsDevShmKb` | {'int': 5189} |
| `tmpfsOtherKb` | {'int': 5189} |
| `tmpfsRunKb` | {'int': 5189} |
| `tmpfsRunUserKb` | {'int': 5189} |
| `tmpfsTailnetKb` | {'int': 5189} |
| `tmpfsTotalUsedKb` | {'int': 5189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5189} |
| `boundedLogPssKb` | {'int': 5189} |
| `boxNodeOtherPssKb` | {'int': 5189} |
| `boxSystemPssKb` | {'int': 5189} |
| `cookiePersistPssKb` | {'int': 5189} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5189} |
| `desktopOtherPssKb` | {'int': 5189} |
| `egressTunnelPssKb` | {'int': 5189} |
| `execDaemonPrimaryPssKb` | {'int': 5189} |
| `execDaemonWindowProcesses` | {'int': 5189} |
| `execDaemonWindowPssKb` | {'int': 5189} |
| `exitWatchPssKb` | {'int': 5189} |
| `kind` | {'str': 5189} |
| `memoryTuning` | {'bool': 5189} |
| `memoryWatchPssKb` | {'int': 5189} |
| `picomPssKb` | {'int': 5189} |
| `playwrightServerPssKb` | {'int': 5189} |
| `playwrightWorkerPssKb` | {'int': 5189} |
| `sandHostPssKb` | {'int': 5189} |
| `sessionSyncPssKb` | {'int': 5189} |
| `storeFusePssKb` | {'int': 5189} |
| `supervisorPssKb` | {'int': 5189} |
| `systemdJournaldPssKb` | {'int': 5189} |
| `systemdOtherPssKb` | {'int': 5189} |
| `trustAnchorsPssKb` | {'int': 5189} |
| `uaGovernorPssKb` | {'int': 5189} |
| `unrecognizedNodeProcesses` | {'int': 5189} |
| `unrecognizedNodePssKb` | {'int': 5189} |
| `unrecognizedOtherPssKb` | {'int': 5189} |
| `webBotAuthPssKb` | {'int': 5189} |
| `websockifyPssKb` | {'int': 5189} |
| `windowRouterPssKb` | {'int': 5189} |
| `x11vncPssKb` | {'int': 5189} |
| `xfcePanelPssKb` | {'int': 5189} |
| `xfwm4PssKb` | {'int': 5189} |
| `xvfbPssKb` | {'int': 5189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
