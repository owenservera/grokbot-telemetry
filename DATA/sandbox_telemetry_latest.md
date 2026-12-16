# sandbox_telemetry_parse — 2026-12-16 23:12:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4120850 lines=8971
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4018 |
| `process_role_sample` | 4018 |
| `store_fuse_start` | 925 |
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
| `chromeBrowserPssKb` | {'int': 4018} |
| `chromeGpuPssKb` | {'int': 4018} |
| `chromeOtherPssKb` | {'int': 4018} |
| `chromeProcesses` | {'int': 4018} |
| `chromeProfiles` | {'int': 4018} |
| `chromeRendererMaxPssKb` | {'int': 4018} |
| `chromeRendererPssKb` | {'int': 4018} |
| `chromeRenderers` | {'int': 4018} |
| `chromeTabs` | {'int': 4018} |
| `chromeTabsProbedProfiles` | {'int': 4018} |
| `chromeUtilityPssKb` | {'int': 4018} |
| `desktopPssKb` | {'int': 4018} |
| `hostPssKb` | {'int': 4018} |
| `kind` | {'str': 4018} |
| `memAvailableKb` | {'int': 4018} |
| `memTotalKb` | {'int': 4018} |
| `otherPssKb` | {'int': 4018} |
| `processes` | {'int': 4018} |
| `pssFallbackProcesses` | {'int': 4018} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4018} |
| `boundedLogPssKb` | {'int': 4018} |
| `boxNodeOtherPssKb` | {'int': 4018} |
| `cookiePersistPssKb` | {'int': 4018} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4018} |
| `execDaemonWindowProcesses` | {'int': 4018} |
| `execDaemonWindowPssKb` | {'int': 4018} |
| `kind` | {'str': 4018} |
| `playwrightServerPssKb` | {'int': 4018} |
| `playwrightWorkerPssKb` | {'int': 4018} |
| `sandHostPssKb` | {'int': 4018} |
| `sessionSyncPssKb` | {'int': 4018} |
| `supervisorPssKb` | {'int': 4018} |
| `uaGovernorPssKb` | {'int': 4018} |
| `unrecognizedNodeProcesses` | {'int': 4018} |
| `unrecognizedNodePssKb` | {'int': 4018} |
| `webBotAuthPssKb` | {'int': 4018} |
| `windowRouterPssKb` | {'int': 4018} |
| `xfcePanelPssKb` | {'int': 4018} |
| `xvfbPssKb` | {'int': 4018} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 925} |
| `kind` | {'str': 925} |
| `source` | {'str': 925} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4018 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
