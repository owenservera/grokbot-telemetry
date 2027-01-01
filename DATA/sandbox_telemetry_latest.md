# sandbox_telemetry_parse — 2027-01-01 19:26:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6621648 lines=9465
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4271 |
| `process_role_sample` | 4271 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 4271} |
| `chromeGpuPssKb` | {'int': 4271} |
| `chromeOtherPssKb` | {'int': 4271} |
| `chromeProcesses` | {'int': 4271} |
| `chromeProfiles` | {'int': 4271} |
| `chromeRendererMaxPssKb` | {'int': 4271} |
| `chromeRendererPssKb` | {'int': 4271} |
| `chromeRenderers` | {'int': 4271} |
| `chromeTabs` | {'int': 4271} |
| `chromeTabsProbedProfiles` | {'int': 4271} |
| `chromeUtilityPssKb` | {'int': 4271} |
| `desktopPssKb` | {'int': 4271} |
| `hostPssKb` | {'int': 4271} |
| `initMode` | {'str': 4271} |
| `kind` | {'str': 4271} |
| `memAvailableKb` | {'int': 4271} |
| `memTotalKb` | {'int': 4271} |
| `memoryTuning` | {'bool': 4271} |
| `otherPssKb` | {'int': 4271} |
| `processes` | {'int': 4271} |
| `pssFallbackProcesses` | {'int': 4271} |
| `pssShmemKb` | {'int': 4271} |
| `shmemKb` | {'int': 4271} |
| `systemdProcesses` | {'int': 4271} |
| `systemdPssKb` | {'int': 4271} |
| `tmpfsDevShmKb` | {'int': 4271} |
| `tmpfsOtherKb` | {'int': 4271} |
| `tmpfsRunKb` | {'int': 4271} |
| `tmpfsRunUserKb` | {'int': 4271} |
| `tmpfsTailnetKb` | {'int': 4271} |
| `tmpfsTotalUsedKb` | {'int': 4271} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4271} |
| `boundedLogPssKb` | {'int': 4271} |
| `boxNodeOtherPssKb` | {'int': 4271} |
| `boxSystemPssKb` | {'int': 4271} |
| `cookiePersistPssKb` | {'int': 4271} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4271} |
| `desktopOtherPssKb` | {'int': 4271} |
| `egressTunnelPssKb` | {'int': 4271} |
| `execDaemonPrimaryPssKb` | {'int': 4271} |
| `execDaemonWindowProcesses` | {'int': 4271} |
| `execDaemonWindowPssKb` | {'int': 4271} |
| `exitWatchPssKb` | {'int': 4271} |
| `kind` | {'str': 4271} |
| `memoryTuning` | {'bool': 4271} |
| `memoryWatchPssKb` | {'int': 4271} |
| `picomPssKb` | {'int': 4271} |
| `playwrightServerPssKb` | {'int': 4271} |
| `playwrightWorkerPssKb` | {'int': 4271} |
| `sandHostPssKb` | {'int': 4271} |
| `sessionSyncPssKb` | {'int': 4271} |
| `storeFusePssKb` | {'int': 4271} |
| `supervisorPssKb` | {'int': 4271} |
| `systemdJournaldPssKb` | {'int': 4271} |
| `systemdOtherPssKb` | {'int': 4271} |
| `trustAnchorsPssKb` | {'int': 4271} |
| `uaGovernorPssKb` | {'int': 4271} |
| `unrecognizedNodeProcesses` | {'int': 4271} |
| `unrecognizedNodePssKb` | {'int': 4271} |
| `unrecognizedOtherPssKb` | {'int': 4271} |
| `webBotAuthPssKb` | {'int': 4271} |
| `websockifyPssKb` | {'int': 4271} |
| `windowRouterPssKb` | {'int': 4271} |
| `x11vncPssKb` | {'int': 4271} |
| `xfcePanelPssKb` | {'int': 4271} |
| `xfwm4PssKb` | {'int': 4271} |
| `xvfbPssKb` | {'int': 4271} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4271 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
