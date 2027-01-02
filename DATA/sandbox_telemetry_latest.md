# sandbox_telemetry_parse — 2027-01-02 11:39:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7686298 lines=10980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4958 |
| `process_role_sample` | 4958 |
| `store_fuse_start` | 1052 |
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
| `chromeBrowserPssKb` | {'int': 4958} |
| `chromeGpuPssKb` | {'int': 4958} |
| `chromeOtherPssKb` | {'int': 4958} |
| `chromeProcesses` | {'int': 4958} |
| `chromeProfiles` | {'int': 4958} |
| `chromeRendererMaxPssKb` | {'int': 4958} |
| `chromeRendererPssKb` | {'int': 4958} |
| `chromeRenderers` | {'int': 4958} |
| `chromeTabs` | {'int': 4958} |
| `chromeTabsProbedProfiles` | {'int': 4958} |
| `chromeUtilityPssKb` | {'int': 4958} |
| `desktopPssKb` | {'int': 4958} |
| `hostPssKb` | {'int': 4958} |
| `initMode` | {'str': 4958} |
| `kind` | {'str': 4958} |
| `memAvailableKb` | {'int': 4958} |
| `memTotalKb` | {'int': 4958} |
| `memoryTuning` | {'bool': 4958} |
| `otherPssKb` | {'int': 4958} |
| `processes` | {'int': 4958} |
| `pssFallbackProcesses` | {'int': 4958} |
| `pssShmemKb` | {'int': 4958} |
| `shmemKb` | {'int': 4958} |
| `systemdProcesses` | {'int': 4958} |
| `systemdPssKb` | {'int': 4958} |
| `tmpfsDevShmKb` | {'int': 4958} |
| `tmpfsOtherKb` | {'int': 4958} |
| `tmpfsRunKb` | {'int': 4958} |
| `tmpfsRunUserKb` | {'int': 4958} |
| `tmpfsTailnetKb` | {'int': 4958} |
| `tmpfsTotalUsedKb` | {'int': 4958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4958} |
| `boundedLogPssKb` | {'int': 4958} |
| `boxNodeOtherPssKb` | {'int': 4958} |
| `boxSystemPssKb` | {'int': 4958} |
| `cookiePersistPssKb` | {'int': 4958} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4958} |
| `desktopOtherPssKb` | {'int': 4958} |
| `egressTunnelPssKb` | {'int': 4958} |
| `execDaemonPrimaryPssKb` | {'int': 4958} |
| `execDaemonWindowProcesses` | {'int': 4958} |
| `execDaemonWindowPssKb` | {'int': 4958} |
| `exitWatchPssKb` | {'int': 4958} |
| `kind` | {'str': 4958} |
| `memoryTuning` | {'bool': 4958} |
| `memoryWatchPssKb` | {'int': 4958} |
| `picomPssKb` | {'int': 4958} |
| `playwrightServerPssKb` | {'int': 4958} |
| `playwrightWorkerPssKb` | {'int': 4958} |
| `sandHostPssKb` | {'int': 4958} |
| `sessionSyncPssKb` | {'int': 4958} |
| `storeFusePssKb` | {'int': 4958} |
| `supervisorPssKb` | {'int': 4958} |
| `systemdJournaldPssKb` | {'int': 4958} |
| `systemdOtherPssKb` | {'int': 4958} |
| `trustAnchorsPssKb` | {'int': 4958} |
| `uaGovernorPssKb` | {'int': 4958} |
| `unrecognizedNodeProcesses` | {'int': 4958} |
| `unrecognizedNodePssKb` | {'int': 4958} |
| `unrecognizedOtherPssKb` | {'int': 4958} |
| `webBotAuthPssKb` | {'int': 4958} |
| `websockifyPssKb` | {'int': 4958} |
| `windowRouterPssKb` | {'int': 4958} |
| `x11vncPssKb` | {'int': 4958} |
| `xfcePanelPssKb` | {'int': 4958} |
| `xfwm4PssKb` | {'int': 4958} |
| `xvfbPssKb` | {'int': 4958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1052} |
| `kind` | {'str': 1052} |
| `source` | {'str': 1052} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
