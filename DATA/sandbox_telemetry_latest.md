# sandbox_telemetry_parse — 2027-01-01 03:03:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5575651 lines=7957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3597 |
| `process_role_sample` | 3597 |
| `store_fuse_start` | 751 |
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
| `chromeBrowserPssKb` | {'int': 3597} |
| `chromeGpuPssKb` | {'int': 3597} |
| `chromeOtherPssKb` | {'int': 3597} |
| `chromeProcesses` | {'int': 3597} |
| `chromeProfiles` | {'int': 3597} |
| `chromeRendererMaxPssKb` | {'int': 3597} |
| `chromeRendererPssKb` | {'int': 3597} |
| `chromeRenderers` | {'int': 3597} |
| `chromeTabs` | {'int': 3597} |
| `chromeTabsProbedProfiles` | {'int': 3597} |
| `chromeUtilityPssKb` | {'int': 3597} |
| `desktopPssKb` | {'int': 3597} |
| `hostPssKb` | {'int': 3597} |
| `initMode` | {'str': 3597} |
| `kind` | {'str': 3597} |
| `memAvailableKb` | {'int': 3597} |
| `memTotalKb` | {'int': 3597} |
| `memoryTuning` | {'bool': 3597} |
| `otherPssKb` | {'int': 3597} |
| `processes` | {'int': 3597} |
| `pssFallbackProcesses` | {'int': 3597} |
| `pssShmemKb` | {'int': 3597} |
| `shmemKb` | {'int': 3597} |
| `systemdProcesses` | {'int': 3597} |
| `systemdPssKb` | {'int': 3597} |
| `tmpfsDevShmKb` | {'int': 3597} |
| `tmpfsOtherKb` | {'int': 3597} |
| `tmpfsRunKb` | {'int': 3597} |
| `tmpfsRunUserKb` | {'int': 3597} |
| `tmpfsTailnetKb` | {'int': 3597} |
| `tmpfsTotalUsedKb` | {'int': 3597} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3597} |
| `boundedLogPssKb` | {'int': 3597} |
| `boxNodeOtherPssKb` | {'int': 3597} |
| `boxSystemPssKb` | {'int': 3597} |
| `cookiePersistPssKb` | {'int': 3597} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3597} |
| `desktopOtherPssKb` | {'int': 3597} |
| `egressTunnelPssKb` | {'int': 3597} |
| `execDaemonPrimaryPssKb` | {'int': 3597} |
| `execDaemonWindowProcesses` | {'int': 3597} |
| `execDaemonWindowPssKb` | {'int': 3597} |
| `exitWatchPssKb` | {'int': 3597} |
| `kind` | {'str': 3597} |
| `memoryTuning` | {'bool': 3597} |
| `memoryWatchPssKb` | {'int': 3597} |
| `picomPssKb` | {'int': 3597} |
| `playwrightServerPssKb` | {'int': 3597} |
| `playwrightWorkerPssKb` | {'int': 3597} |
| `sandHostPssKb` | {'int': 3597} |
| `sessionSyncPssKb` | {'int': 3597} |
| `storeFusePssKb` | {'int': 3597} |
| `supervisorPssKb` | {'int': 3597} |
| `systemdJournaldPssKb` | {'int': 3597} |
| `systemdOtherPssKb` | {'int': 3597} |
| `trustAnchorsPssKb` | {'int': 3597} |
| `uaGovernorPssKb` | {'int': 3597} |
| `unrecognizedNodeProcesses` | {'int': 3597} |
| `unrecognizedNodePssKb` | {'int': 3597} |
| `unrecognizedOtherPssKb` | {'int': 3597} |
| `webBotAuthPssKb` | {'int': 3597} |
| `websockifyPssKb` | {'int': 3597} |
| `windowRouterPssKb` | {'int': 3597} |
| `x11vncPssKb` | {'int': 3597} |
| `xfcePanelPssKb` | {'int': 3597} |
| `xfwm4PssKb` | {'int': 3597} |
| `xvfbPssKb` | {'int': 3597} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 751} |
| `kind` | {'str': 751} |
| `source` | {'str': 751} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3597 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
