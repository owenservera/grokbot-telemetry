# sandbox_telemetry_parse — 2026-12-29 11:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1449212 lines=2065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 935 |
| `process_role_sample` | 935 |
| `store_fuse_start` | 187 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 935} |
| `chromeGpuPssKb` | {'int': 935} |
| `chromeOtherPssKb` | {'int': 935} |
| `chromeProcesses` | {'int': 935} |
| `chromeProfiles` | {'int': 935} |
| `chromeRendererMaxPssKb` | {'int': 935} |
| `chromeRendererPssKb` | {'int': 935} |
| `chromeRenderers` | {'int': 935} |
| `chromeTabs` | {'int': 935} |
| `chromeTabsProbedProfiles` | {'int': 935} |
| `chromeUtilityPssKb` | {'int': 935} |
| `desktopPssKb` | {'int': 935} |
| `hostPssKb` | {'int': 935} |
| `initMode` | {'str': 935} |
| `kind` | {'str': 935} |
| `memAvailableKb` | {'int': 935} |
| `memTotalKb` | {'int': 935} |
| `memoryTuning` | {'bool': 935} |
| `otherPssKb` | {'int': 935} |
| `processes` | {'int': 935} |
| `pssFallbackProcesses` | {'int': 935} |
| `pssShmemKb` | {'int': 935} |
| `shmemKb` | {'int': 935} |
| `systemdProcesses` | {'int': 935} |
| `systemdPssKb` | {'int': 935} |
| `tmpfsDevShmKb` | {'int': 935} |
| `tmpfsOtherKb` | {'int': 935} |
| `tmpfsRunKb` | {'int': 935} |
| `tmpfsRunUserKb` | {'int': 935} |
| `tmpfsTailnetKb` | {'int': 935} |
| `tmpfsTotalUsedKb` | {'int': 935} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 935} |
| `boundedLogPssKb` | {'int': 935} |
| `boxNodeOtherPssKb` | {'int': 935} |
| `boxSystemPssKb` | {'int': 935} |
| `cookiePersistPssKb` | {'int': 935} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 935} |
| `desktopOtherPssKb` | {'int': 935} |
| `egressTunnelPssKb` | {'int': 935} |
| `execDaemonPrimaryPssKb` | {'int': 935} |
| `execDaemonWindowProcesses` | {'int': 935} |
| `execDaemonWindowPssKb` | {'int': 935} |
| `exitWatchPssKb` | {'int': 935} |
| `kind` | {'str': 935} |
| `memoryTuning` | {'bool': 935} |
| `memoryWatchPssKb` | {'int': 935} |
| `picomPssKb` | {'int': 935} |
| `playwrightServerPssKb` | {'int': 935} |
| `playwrightWorkerPssKb` | {'int': 935} |
| `sandHostPssKb` | {'int': 935} |
| `sessionSyncPssKb` | {'int': 935} |
| `storeFusePssKb` | {'int': 935} |
| `supervisorPssKb` | {'int': 935} |
| `systemdJournaldPssKb` | {'int': 935} |
| `systemdOtherPssKb` | {'int': 935} |
| `trustAnchorsPssKb` | {'int': 935} |
| `uaGovernorPssKb` | {'int': 935} |
| `unrecognizedNodeProcesses` | {'int': 935} |
| `unrecognizedNodePssKb` | {'int': 935} |
| `unrecognizedOtherPssKb` | {'int': 935} |
| `webBotAuthPssKb` | {'int': 935} |
| `websockifyPssKb` | {'int': 935} |
| `windowRouterPssKb` | {'int': 935} |
| `x11vncPssKb` | {'int': 935} |
| `xfcePanelPssKb` | {'int': 935} |
| `xfwm4PssKb` | {'int': 935} |
| `xvfbPssKb` | {'int': 935} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 187} |
| `kind` | {'str': 187} |
| `source` | {'str': 187} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=935 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
