# sandbox_telemetry_parse — 2027-01-01 22:14:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6805961 lines=9726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4390 |
| `process_role_sample` | 4390 |
| `store_fuse_start` | 934 |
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
| `chromeBrowserPssKb` | {'int': 4390} |
| `chromeGpuPssKb` | {'int': 4390} |
| `chromeOtherPssKb` | {'int': 4390} |
| `chromeProcesses` | {'int': 4390} |
| `chromeProfiles` | {'int': 4390} |
| `chromeRendererMaxPssKb` | {'int': 4390} |
| `chromeRendererPssKb` | {'int': 4390} |
| `chromeRenderers` | {'int': 4390} |
| `chromeTabs` | {'int': 4390} |
| `chromeTabsProbedProfiles` | {'int': 4390} |
| `chromeUtilityPssKb` | {'int': 4390} |
| `desktopPssKb` | {'int': 4390} |
| `hostPssKb` | {'int': 4390} |
| `initMode` | {'str': 4390} |
| `kind` | {'str': 4390} |
| `memAvailableKb` | {'int': 4390} |
| `memTotalKb` | {'int': 4390} |
| `memoryTuning` | {'bool': 4390} |
| `otherPssKb` | {'int': 4390} |
| `processes` | {'int': 4390} |
| `pssFallbackProcesses` | {'int': 4390} |
| `pssShmemKb` | {'int': 4390} |
| `shmemKb` | {'int': 4390} |
| `systemdProcesses` | {'int': 4390} |
| `systemdPssKb` | {'int': 4390} |
| `tmpfsDevShmKb` | {'int': 4390} |
| `tmpfsOtherKb` | {'int': 4390} |
| `tmpfsRunKb` | {'int': 4390} |
| `tmpfsRunUserKb` | {'int': 4390} |
| `tmpfsTailnetKb` | {'int': 4390} |
| `tmpfsTotalUsedKb` | {'int': 4390} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4390} |
| `boundedLogPssKb` | {'int': 4390} |
| `boxNodeOtherPssKb` | {'int': 4390} |
| `boxSystemPssKb` | {'int': 4390} |
| `cookiePersistPssKb` | {'int': 4390} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4390} |
| `desktopOtherPssKb` | {'int': 4390} |
| `egressTunnelPssKb` | {'int': 4390} |
| `execDaemonPrimaryPssKb` | {'int': 4390} |
| `execDaemonWindowProcesses` | {'int': 4390} |
| `execDaemonWindowPssKb` | {'int': 4390} |
| `exitWatchPssKb` | {'int': 4390} |
| `kind` | {'str': 4390} |
| `memoryTuning` | {'bool': 4390} |
| `memoryWatchPssKb` | {'int': 4390} |
| `picomPssKb` | {'int': 4390} |
| `playwrightServerPssKb` | {'int': 4390} |
| `playwrightWorkerPssKb` | {'int': 4390} |
| `sandHostPssKb` | {'int': 4390} |
| `sessionSyncPssKb` | {'int': 4390} |
| `storeFusePssKb` | {'int': 4390} |
| `supervisorPssKb` | {'int': 4390} |
| `systemdJournaldPssKb` | {'int': 4390} |
| `systemdOtherPssKb` | {'int': 4390} |
| `trustAnchorsPssKb` | {'int': 4390} |
| `uaGovernorPssKb` | {'int': 4390} |
| `unrecognizedNodeProcesses` | {'int': 4390} |
| `unrecognizedNodePssKb` | {'int': 4390} |
| `unrecognizedOtherPssKb` | {'int': 4390} |
| `webBotAuthPssKb` | {'int': 4390} |
| `websockifyPssKb` | {'int': 4390} |
| `windowRouterPssKb` | {'int': 4390} |
| `x11vncPssKb` | {'int': 4390} |
| `xfcePanelPssKb` | {'int': 4390} |
| `xfwm4PssKb` | {'int': 4390} |
| `xvfbPssKb` | {'int': 4390} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 934} |
| `kind` | {'str': 934} |
| `source` | {'str': 934} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4390 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
