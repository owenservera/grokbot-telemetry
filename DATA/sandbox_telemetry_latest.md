# sandbox_telemetry_parse — 2027-01-02 01:22:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7002825 lines=10007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4517 |
| `process_role_sample` | 4517 |
| `store_fuse_start` | 961 |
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
| `chromeBrowserPssKb` | {'int': 4517} |
| `chromeGpuPssKb` | {'int': 4517} |
| `chromeOtherPssKb` | {'int': 4517} |
| `chromeProcesses` | {'int': 4517} |
| `chromeProfiles` | {'int': 4517} |
| `chromeRendererMaxPssKb` | {'int': 4517} |
| `chromeRendererPssKb` | {'int': 4517} |
| `chromeRenderers` | {'int': 4517} |
| `chromeTabs` | {'int': 4517} |
| `chromeTabsProbedProfiles` | {'int': 4517} |
| `chromeUtilityPssKb` | {'int': 4517} |
| `desktopPssKb` | {'int': 4517} |
| `hostPssKb` | {'int': 4517} |
| `initMode` | {'str': 4517} |
| `kind` | {'str': 4517} |
| `memAvailableKb` | {'int': 4517} |
| `memTotalKb` | {'int': 4517} |
| `memoryTuning` | {'bool': 4517} |
| `otherPssKb` | {'int': 4517} |
| `processes` | {'int': 4517} |
| `pssFallbackProcesses` | {'int': 4517} |
| `pssShmemKb` | {'int': 4517} |
| `shmemKb` | {'int': 4517} |
| `systemdProcesses` | {'int': 4517} |
| `systemdPssKb` | {'int': 4517} |
| `tmpfsDevShmKb` | {'int': 4517} |
| `tmpfsOtherKb` | {'int': 4517} |
| `tmpfsRunKb` | {'int': 4517} |
| `tmpfsRunUserKb` | {'int': 4517} |
| `tmpfsTailnetKb` | {'int': 4517} |
| `tmpfsTotalUsedKb` | {'int': 4517} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4517} |
| `boundedLogPssKb` | {'int': 4517} |
| `boxNodeOtherPssKb` | {'int': 4517} |
| `boxSystemPssKb` | {'int': 4517} |
| `cookiePersistPssKb` | {'int': 4517} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4517} |
| `desktopOtherPssKb` | {'int': 4517} |
| `egressTunnelPssKb` | {'int': 4517} |
| `execDaemonPrimaryPssKb` | {'int': 4517} |
| `execDaemonWindowProcesses` | {'int': 4517} |
| `execDaemonWindowPssKb` | {'int': 4517} |
| `exitWatchPssKb` | {'int': 4517} |
| `kind` | {'str': 4517} |
| `memoryTuning` | {'bool': 4517} |
| `memoryWatchPssKb` | {'int': 4517} |
| `picomPssKb` | {'int': 4517} |
| `playwrightServerPssKb` | {'int': 4517} |
| `playwrightWorkerPssKb` | {'int': 4517} |
| `sandHostPssKb` | {'int': 4517} |
| `sessionSyncPssKb` | {'int': 4517} |
| `storeFusePssKb` | {'int': 4517} |
| `supervisorPssKb` | {'int': 4517} |
| `systemdJournaldPssKb` | {'int': 4517} |
| `systemdOtherPssKb` | {'int': 4517} |
| `trustAnchorsPssKb` | {'int': 4517} |
| `uaGovernorPssKb` | {'int': 4517} |
| `unrecognizedNodeProcesses` | {'int': 4517} |
| `unrecognizedNodePssKb` | {'int': 4517} |
| `unrecognizedOtherPssKb` | {'int': 4517} |
| `webBotAuthPssKb` | {'int': 4517} |
| `websockifyPssKb` | {'int': 4517} |
| `windowRouterPssKb` | {'int': 4517} |
| `x11vncPssKb` | {'int': 4517} |
| `xfcePanelPssKb` | {'int': 4517} |
| `xfwm4PssKb` | {'int': 4517} |
| `xvfbPssKb` | {'int': 4517} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 961} |
| `kind` | {'str': 961} |
| `source` | {'str': 961} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4517 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
