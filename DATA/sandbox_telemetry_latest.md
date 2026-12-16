# sandbox_telemetry_parse — 2026-12-16 07:37:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3408979 lines=7461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3323 |
| `process_role_sample` | 3323 |
| `store_fuse_start` | 805 |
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
| `chromeBrowserPssKb` | {'int': 3323} |
| `chromeGpuPssKb` | {'int': 3323} |
| `chromeOtherPssKb` | {'int': 3323} |
| `chromeProcesses` | {'int': 3323} |
| `chromeProfiles` | {'int': 3323} |
| `chromeRendererMaxPssKb` | {'int': 3323} |
| `chromeRendererPssKb` | {'int': 3323} |
| `chromeRenderers` | {'int': 3323} |
| `chromeTabs` | {'int': 3323} |
| `chromeTabsProbedProfiles` | {'int': 3323} |
| `chromeUtilityPssKb` | {'int': 3323} |
| `desktopPssKb` | {'int': 3323} |
| `hostPssKb` | {'int': 3323} |
| `kind` | {'str': 3323} |
| `memAvailableKb` | {'int': 3323} |
| `memTotalKb` | {'int': 3323} |
| `otherPssKb` | {'int': 3323} |
| `processes` | {'int': 3323} |
| `pssFallbackProcesses` | {'int': 3323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3323} |
| `boundedLogPssKb` | {'int': 3323} |
| `boxNodeOtherPssKb` | {'int': 3323} |
| `cookiePersistPssKb` | {'int': 3323} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3323} |
| `execDaemonWindowProcesses` | {'int': 3323} |
| `execDaemonWindowPssKb` | {'int': 3323} |
| `kind` | {'str': 3323} |
| `playwrightServerPssKb` | {'int': 3323} |
| `playwrightWorkerPssKb` | {'int': 3323} |
| `sandHostPssKb` | {'int': 3323} |
| `sessionSyncPssKb` | {'int': 3323} |
| `supervisorPssKb` | {'int': 3323} |
| `uaGovernorPssKb` | {'int': 3323} |
| `unrecognizedNodeProcesses` | {'int': 3323} |
| `unrecognizedNodePssKb` | {'int': 3323} |
| `webBotAuthPssKb` | {'int': 3323} |
| `windowRouterPssKb` | {'int': 3323} |
| `xfcePanelPssKb` | {'int': 3323} |
| `xvfbPssKb` | {'int': 3323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
