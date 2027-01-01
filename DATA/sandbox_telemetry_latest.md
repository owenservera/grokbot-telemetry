# sandbox_telemetry_parse — 2027-01-01 04:14:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5648596 lines=8062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3644 |
| `process_role_sample` | 3644 |
| `store_fuse_start` | 762 |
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
| `chromeBrowserPssKb` | {'int': 3644} |
| `chromeGpuPssKb` | {'int': 3644} |
| `chromeOtherPssKb` | {'int': 3644} |
| `chromeProcesses` | {'int': 3644} |
| `chromeProfiles` | {'int': 3644} |
| `chromeRendererMaxPssKb` | {'int': 3644} |
| `chromeRendererPssKb` | {'int': 3644} |
| `chromeRenderers` | {'int': 3644} |
| `chromeTabs` | {'int': 3644} |
| `chromeTabsProbedProfiles` | {'int': 3644} |
| `chromeUtilityPssKb` | {'int': 3644} |
| `desktopPssKb` | {'int': 3644} |
| `hostPssKb` | {'int': 3644} |
| `initMode` | {'str': 3644} |
| `kind` | {'str': 3644} |
| `memAvailableKb` | {'int': 3644} |
| `memTotalKb` | {'int': 3644} |
| `memoryTuning` | {'bool': 3644} |
| `otherPssKb` | {'int': 3644} |
| `processes` | {'int': 3644} |
| `pssFallbackProcesses` | {'int': 3644} |
| `pssShmemKb` | {'int': 3644} |
| `shmemKb` | {'int': 3644} |
| `systemdProcesses` | {'int': 3644} |
| `systemdPssKb` | {'int': 3644} |
| `tmpfsDevShmKb` | {'int': 3644} |
| `tmpfsOtherKb` | {'int': 3644} |
| `tmpfsRunKb` | {'int': 3644} |
| `tmpfsRunUserKb` | {'int': 3644} |
| `tmpfsTailnetKb` | {'int': 3644} |
| `tmpfsTotalUsedKb` | {'int': 3644} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3644} |
| `boundedLogPssKb` | {'int': 3644} |
| `boxNodeOtherPssKb` | {'int': 3644} |
| `boxSystemPssKb` | {'int': 3644} |
| `cookiePersistPssKb` | {'int': 3644} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3644} |
| `desktopOtherPssKb` | {'int': 3644} |
| `egressTunnelPssKb` | {'int': 3644} |
| `execDaemonPrimaryPssKb` | {'int': 3644} |
| `execDaemonWindowProcesses` | {'int': 3644} |
| `execDaemonWindowPssKb` | {'int': 3644} |
| `exitWatchPssKb` | {'int': 3644} |
| `kind` | {'str': 3644} |
| `memoryTuning` | {'bool': 3644} |
| `memoryWatchPssKb` | {'int': 3644} |
| `picomPssKb` | {'int': 3644} |
| `playwrightServerPssKb` | {'int': 3644} |
| `playwrightWorkerPssKb` | {'int': 3644} |
| `sandHostPssKb` | {'int': 3644} |
| `sessionSyncPssKb` | {'int': 3644} |
| `storeFusePssKb` | {'int': 3644} |
| `supervisorPssKb` | {'int': 3644} |
| `systemdJournaldPssKb` | {'int': 3644} |
| `systemdOtherPssKb` | {'int': 3644} |
| `trustAnchorsPssKb` | {'int': 3644} |
| `uaGovernorPssKb` | {'int': 3644} |
| `unrecognizedNodeProcesses` | {'int': 3644} |
| `unrecognizedNodePssKb` | {'int': 3644} |
| `unrecognizedOtherPssKb` | {'int': 3644} |
| `webBotAuthPssKb` | {'int': 3644} |
| `websockifyPssKb` | {'int': 3644} |
| `windowRouterPssKb` | {'int': 3644} |
| `x11vncPssKb` | {'int': 3644} |
| `xfcePanelPssKb` | {'int': 3644} |
| `xfwm4PssKb` | {'int': 3644} |
| `xvfbPssKb` | {'int': 3644} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 762} |
| `kind` | {'str': 762} |
| `source` | {'str': 762} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3644 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
