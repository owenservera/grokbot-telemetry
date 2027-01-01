# sandbox_telemetry_parse — 2027-01-01 06:43:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5811765 lines=8300
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3749 |
| `process_role_sample` | 3749 |
| `store_fuse_start` | 790 |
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
| `chromeBrowserPssKb` | {'int': 3749} |
| `chromeGpuPssKb` | {'int': 3749} |
| `chromeOtherPssKb` | {'int': 3749} |
| `chromeProcesses` | {'int': 3749} |
| `chromeProfiles` | {'int': 3749} |
| `chromeRendererMaxPssKb` | {'int': 3749} |
| `chromeRendererPssKb` | {'int': 3749} |
| `chromeRenderers` | {'int': 3749} |
| `chromeTabs` | {'int': 3749} |
| `chromeTabsProbedProfiles` | {'int': 3749} |
| `chromeUtilityPssKb` | {'int': 3749} |
| `desktopPssKb` | {'int': 3749} |
| `hostPssKb` | {'int': 3749} |
| `initMode` | {'str': 3749} |
| `kind` | {'str': 3749} |
| `memAvailableKb` | {'int': 3749} |
| `memTotalKb` | {'int': 3749} |
| `memoryTuning` | {'bool': 3749} |
| `otherPssKb` | {'int': 3749} |
| `processes` | {'int': 3749} |
| `pssFallbackProcesses` | {'int': 3749} |
| `pssShmemKb` | {'int': 3749} |
| `shmemKb` | {'int': 3749} |
| `systemdProcesses` | {'int': 3749} |
| `systemdPssKb` | {'int': 3749} |
| `tmpfsDevShmKb` | {'int': 3749} |
| `tmpfsOtherKb` | {'int': 3749} |
| `tmpfsRunKb` | {'int': 3749} |
| `tmpfsRunUserKb` | {'int': 3749} |
| `tmpfsTailnetKb` | {'int': 3749} |
| `tmpfsTotalUsedKb` | {'int': 3749} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3749} |
| `boundedLogPssKb` | {'int': 3749} |
| `boxNodeOtherPssKb` | {'int': 3749} |
| `boxSystemPssKb` | {'int': 3749} |
| `cookiePersistPssKb` | {'int': 3749} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3749} |
| `desktopOtherPssKb` | {'int': 3749} |
| `egressTunnelPssKb` | {'int': 3749} |
| `execDaemonPrimaryPssKb` | {'int': 3749} |
| `execDaemonWindowProcesses` | {'int': 3749} |
| `execDaemonWindowPssKb` | {'int': 3749} |
| `exitWatchPssKb` | {'int': 3749} |
| `kind` | {'str': 3749} |
| `memoryTuning` | {'bool': 3749} |
| `memoryWatchPssKb` | {'int': 3749} |
| `picomPssKb` | {'int': 3749} |
| `playwrightServerPssKb` | {'int': 3749} |
| `playwrightWorkerPssKb` | {'int': 3749} |
| `sandHostPssKb` | {'int': 3749} |
| `sessionSyncPssKb` | {'int': 3749} |
| `storeFusePssKb` | {'int': 3749} |
| `supervisorPssKb` | {'int': 3749} |
| `systemdJournaldPssKb` | {'int': 3749} |
| `systemdOtherPssKb` | {'int': 3749} |
| `trustAnchorsPssKb` | {'int': 3749} |
| `uaGovernorPssKb` | {'int': 3749} |
| `unrecognizedNodeProcesses` | {'int': 3749} |
| `unrecognizedNodePssKb` | {'int': 3749} |
| `unrecognizedOtherPssKb` | {'int': 3749} |
| `webBotAuthPssKb` | {'int': 3749} |
| `websockifyPssKb` | {'int': 3749} |
| `windowRouterPssKb` | {'int': 3749} |
| `x11vncPssKb` | {'int': 3749} |
| `xfcePanelPssKb` | {'int': 3749} |
| `xfwm4PssKb` | {'int': 3749} |
| `xvfbPssKb` | {'int': 3749} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 790} |
| `kind` | {'str': 790} |
| `source` | {'str': 790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3749 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
