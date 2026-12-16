# sandbox_telemetry_parse — 2026-12-16 20:00:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3969232 lines=8649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3870 |
| `process_role_sample` | 3870 |
| `store_fuse_start` | 899 |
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
| `chromeBrowserPssKb` | {'int': 3870} |
| `chromeGpuPssKb` | {'int': 3870} |
| `chromeOtherPssKb` | {'int': 3870} |
| `chromeProcesses` | {'int': 3870} |
| `chromeProfiles` | {'int': 3870} |
| `chromeRendererMaxPssKb` | {'int': 3870} |
| `chromeRendererPssKb` | {'int': 3870} |
| `chromeRenderers` | {'int': 3870} |
| `chromeTabs` | {'int': 3870} |
| `chromeTabsProbedProfiles` | {'int': 3870} |
| `chromeUtilityPssKb` | {'int': 3870} |
| `desktopPssKb` | {'int': 3870} |
| `hostPssKb` | {'int': 3870} |
| `kind` | {'str': 3870} |
| `memAvailableKb` | {'int': 3870} |
| `memTotalKb` | {'int': 3870} |
| `otherPssKb` | {'int': 3870} |
| `processes` | {'int': 3870} |
| `pssFallbackProcesses` | {'int': 3870} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3870} |
| `boundedLogPssKb` | {'int': 3870} |
| `boxNodeOtherPssKb` | {'int': 3870} |
| `cookiePersistPssKb` | {'int': 3870} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3870} |
| `execDaemonWindowProcesses` | {'int': 3870} |
| `execDaemonWindowPssKb` | {'int': 3870} |
| `kind` | {'str': 3870} |
| `playwrightServerPssKb` | {'int': 3870} |
| `playwrightWorkerPssKb` | {'int': 3870} |
| `sandHostPssKb` | {'int': 3870} |
| `sessionSyncPssKb` | {'int': 3870} |
| `supervisorPssKb` | {'int': 3870} |
| `uaGovernorPssKb` | {'int': 3870} |
| `unrecognizedNodeProcesses` | {'int': 3870} |
| `unrecognizedNodePssKb` | {'int': 3870} |
| `webBotAuthPssKb` | {'int': 3870} |
| `windowRouterPssKb` | {'int': 3870} |
| `xfcePanelPssKb` | {'int': 3870} |
| `xvfbPssKb` | {'int': 3870} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 899} |
| `kind` | {'str': 899} |
| `source` | {'str': 899} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3870 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
