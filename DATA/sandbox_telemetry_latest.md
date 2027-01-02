# sandbox_telemetry_parse — 2027-01-02 04:37:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7224261 lines=10320
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4660 |
| `process_role_sample` | 4660 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4660} |
| `chromeGpuPssKb` | {'int': 4660} |
| `chromeOtherPssKb` | {'int': 4660} |
| `chromeProcesses` | {'int': 4660} |
| `chromeProfiles` | {'int': 4660} |
| `chromeRendererMaxPssKb` | {'int': 4660} |
| `chromeRendererPssKb` | {'int': 4660} |
| `chromeRenderers` | {'int': 4660} |
| `chromeTabs` | {'int': 4660} |
| `chromeTabsProbedProfiles` | {'int': 4660} |
| `chromeUtilityPssKb` | {'int': 4660} |
| `desktopPssKb` | {'int': 4660} |
| `hostPssKb` | {'int': 4660} |
| `initMode` | {'str': 4660} |
| `kind` | {'str': 4660} |
| `memAvailableKb` | {'int': 4660} |
| `memTotalKb` | {'int': 4660} |
| `memoryTuning` | {'bool': 4660} |
| `otherPssKb` | {'int': 4660} |
| `processes` | {'int': 4660} |
| `pssFallbackProcesses` | {'int': 4660} |
| `pssShmemKb` | {'int': 4660} |
| `shmemKb` | {'int': 4660} |
| `systemdProcesses` | {'int': 4660} |
| `systemdPssKb` | {'int': 4660} |
| `tmpfsDevShmKb` | {'int': 4660} |
| `tmpfsOtherKb` | {'int': 4660} |
| `tmpfsRunKb` | {'int': 4660} |
| `tmpfsRunUserKb` | {'int': 4660} |
| `tmpfsTailnetKb` | {'int': 4660} |
| `tmpfsTotalUsedKb` | {'int': 4660} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4660} |
| `boundedLogPssKb` | {'int': 4660} |
| `boxNodeOtherPssKb` | {'int': 4660} |
| `boxSystemPssKb` | {'int': 4660} |
| `cookiePersistPssKb` | {'int': 4660} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4660} |
| `desktopOtherPssKb` | {'int': 4660} |
| `egressTunnelPssKb` | {'int': 4660} |
| `execDaemonPrimaryPssKb` | {'int': 4660} |
| `execDaemonWindowProcesses` | {'int': 4660} |
| `execDaemonWindowPssKb` | {'int': 4660} |
| `exitWatchPssKb` | {'int': 4660} |
| `kind` | {'str': 4660} |
| `memoryTuning` | {'bool': 4660} |
| `memoryWatchPssKb` | {'int': 4660} |
| `picomPssKb` | {'int': 4660} |
| `playwrightServerPssKb` | {'int': 4660} |
| `playwrightWorkerPssKb` | {'int': 4660} |
| `sandHostPssKb` | {'int': 4660} |
| `sessionSyncPssKb` | {'int': 4660} |
| `storeFusePssKb` | {'int': 4660} |
| `supervisorPssKb` | {'int': 4660} |
| `systemdJournaldPssKb` | {'int': 4660} |
| `systemdOtherPssKb` | {'int': 4660} |
| `trustAnchorsPssKb` | {'int': 4660} |
| `uaGovernorPssKb` | {'int': 4660} |
| `unrecognizedNodeProcesses` | {'int': 4660} |
| `unrecognizedNodePssKb` | {'int': 4660} |
| `unrecognizedOtherPssKb` | {'int': 4660} |
| `webBotAuthPssKb` | {'int': 4660} |
| `websockifyPssKb` | {'int': 4660} |
| `windowRouterPssKb` | {'int': 4660} |
| `x11vncPssKb` | {'int': 4660} |
| `xfcePanelPssKb` | {'int': 4660} |
| `xfwm4PssKb` | {'int': 4660} |
| `xvfbPssKb` | {'int': 4660} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4660 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
