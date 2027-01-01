# sandbox_telemetry_parse — 2027-01-01 09:16:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5979284 lines=8540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3857 |
| `process_role_sample` | 3857 |
| `store_fuse_start` | 814 |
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
| `chromeBrowserPssKb` | {'int': 3857} |
| `chromeGpuPssKb` | {'int': 3857} |
| `chromeOtherPssKb` | {'int': 3857} |
| `chromeProcesses` | {'int': 3857} |
| `chromeProfiles` | {'int': 3857} |
| `chromeRendererMaxPssKb` | {'int': 3857} |
| `chromeRendererPssKb` | {'int': 3857} |
| `chromeRenderers` | {'int': 3857} |
| `chromeTabs` | {'int': 3857} |
| `chromeTabsProbedProfiles` | {'int': 3857} |
| `chromeUtilityPssKb` | {'int': 3857} |
| `desktopPssKb` | {'int': 3857} |
| `hostPssKb` | {'int': 3857} |
| `initMode` | {'str': 3857} |
| `kind` | {'str': 3857} |
| `memAvailableKb` | {'int': 3857} |
| `memTotalKb` | {'int': 3857} |
| `memoryTuning` | {'bool': 3857} |
| `otherPssKb` | {'int': 3857} |
| `processes` | {'int': 3857} |
| `pssFallbackProcesses` | {'int': 3857} |
| `pssShmemKb` | {'int': 3857} |
| `shmemKb` | {'int': 3857} |
| `systemdProcesses` | {'int': 3857} |
| `systemdPssKb` | {'int': 3857} |
| `tmpfsDevShmKb` | {'int': 3857} |
| `tmpfsOtherKb` | {'int': 3857} |
| `tmpfsRunKb` | {'int': 3857} |
| `tmpfsRunUserKb` | {'int': 3857} |
| `tmpfsTailnetKb` | {'int': 3857} |
| `tmpfsTotalUsedKb` | {'int': 3857} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3857} |
| `boundedLogPssKb` | {'int': 3857} |
| `boxNodeOtherPssKb` | {'int': 3857} |
| `boxSystemPssKb` | {'int': 3857} |
| `cookiePersistPssKb` | {'int': 3857} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3857} |
| `desktopOtherPssKb` | {'int': 3857} |
| `egressTunnelPssKb` | {'int': 3857} |
| `execDaemonPrimaryPssKb` | {'int': 3857} |
| `execDaemonWindowProcesses` | {'int': 3857} |
| `execDaemonWindowPssKb` | {'int': 3857} |
| `exitWatchPssKb` | {'int': 3857} |
| `kind` | {'str': 3857} |
| `memoryTuning` | {'bool': 3857} |
| `memoryWatchPssKb` | {'int': 3857} |
| `picomPssKb` | {'int': 3857} |
| `playwrightServerPssKb` | {'int': 3857} |
| `playwrightWorkerPssKb` | {'int': 3857} |
| `sandHostPssKb` | {'int': 3857} |
| `sessionSyncPssKb` | {'int': 3857} |
| `storeFusePssKb` | {'int': 3857} |
| `supervisorPssKb` | {'int': 3857} |
| `systemdJournaldPssKb` | {'int': 3857} |
| `systemdOtherPssKb` | {'int': 3857} |
| `trustAnchorsPssKb` | {'int': 3857} |
| `uaGovernorPssKb` | {'int': 3857} |
| `unrecognizedNodeProcesses` | {'int': 3857} |
| `unrecognizedNodePssKb` | {'int': 3857} |
| `unrecognizedOtherPssKb` | {'int': 3857} |
| `webBotAuthPssKb` | {'int': 3857} |
| `websockifyPssKb` | {'int': 3857} |
| `windowRouterPssKb` | {'int': 3857} |
| `x11vncPssKb` | {'int': 3857} |
| `xfcePanelPssKb` | {'int': 3857} |
| `xfwm4PssKb` | {'int': 3857} |
| `xvfbPssKb` | {'int': 3857} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 814} |
| `kind` | {'str': 814} |
| `source` | {'str': 814} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3857 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
