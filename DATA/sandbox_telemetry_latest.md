# sandbox_telemetry_parse — 2026-12-17 07:57:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4525257 lines=9839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4412 |
| `process_role_sample` | 4412 |
| `store_fuse_start` | 1005 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4412} |
| `chromeGpuPssKb` | {'int': 4412} |
| `chromeOtherPssKb` | {'int': 4412} |
| `chromeProcesses` | {'int': 4412} |
| `chromeProfiles` | {'int': 4412} |
| `chromeRendererMaxPssKb` | {'int': 4412} |
| `chromeRendererPssKb` | {'int': 4412} |
| `chromeRenderers` | {'int': 4412} |
| `chromeTabs` | {'int': 4412} |
| `chromeTabsProbedProfiles` | {'int': 4412} |
| `chromeUtilityPssKb` | {'int': 4412} |
| `desktopPssKb` | {'int': 4412} |
| `hostPssKb` | {'int': 4412} |
| `kind` | {'str': 4412} |
| `memAvailableKb` | {'int': 4412} |
| `memTotalKb` | {'int': 4412} |
| `otherPssKb` | {'int': 4412} |
| `processes` | {'int': 4412} |
| `pssFallbackProcesses` | {'int': 4412} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4412} |
| `boundedLogPssKb` | {'int': 4412} |
| `boxNodeOtherPssKb` | {'int': 4412} |
| `cookiePersistPssKb` | {'int': 4412} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4412} |
| `execDaemonWindowProcesses` | {'int': 4412} |
| `execDaemonWindowPssKb` | {'int': 4412} |
| `kind` | {'str': 4412} |
| `playwrightServerPssKb` | {'int': 4412} |
| `playwrightWorkerPssKb` | {'int': 4412} |
| `sandHostPssKb` | {'int': 4412} |
| `sessionSyncPssKb` | {'int': 4412} |
| `supervisorPssKb` | {'int': 4412} |
| `uaGovernorPssKb` | {'int': 4412} |
| `unrecognizedNodeProcesses` | {'int': 4412} |
| `unrecognizedNodePssKb` | {'int': 4412} |
| `webBotAuthPssKb` | {'int': 4412} |
| `windowRouterPssKb` | {'int': 4412} |
| `xfcePanelPssKb` | {'int': 4412} |
| `xvfbPssKb` | {'int': 4412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4412 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
