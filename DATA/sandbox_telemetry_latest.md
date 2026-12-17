# sandbox_telemetry_parse — 2026-12-17 19:25:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5051573 lines=10967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4925 |
| `process_role_sample` | 4925 |
| `store_fuse_start` | 1107 |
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
| `chromeBrowserPssKb` | {'int': 4925} |
| `chromeGpuPssKb` | {'int': 4925} |
| `chromeOtherPssKb` | {'int': 4925} |
| `chromeProcesses` | {'int': 4925} |
| `chromeProfiles` | {'int': 4925} |
| `chromeRendererMaxPssKb` | {'int': 4925} |
| `chromeRendererPssKb` | {'int': 4925} |
| `chromeRenderers` | {'int': 4925} |
| `chromeTabs` | {'int': 4925} |
| `chromeTabsProbedProfiles` | {'int': 4925} |
| `chromeUtilityPssKb` | {'int': 4925} |
| `desktopPssKb` | {'int': 4925} |
| `hostPssKb` | {'int': 4925} |
| `kind` | {'str': 4925} |
| `memAvailableKb` | {'int': 4925} |
| `memTotalKb` | {'int': 4925} |
| `otherPssKb` | {'int': 4925} |
| `processes` | {'int': 4925} |
| `pssFallbackProcesses` | {'int': 4925} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4925} |
| `boundedLogPssKb` | {'int': 4925} |
| `boxNodeOtherPssKb` | {'int': 4925} |
| `cookiePersistPssKb` | {'int': 4925} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4925} |
| `execDaemonWindowProcesses` | {'int': 4925} |
| `execDaemonWindowPssKb` | {'int': 4925} |
| `kind` | {'str': 4925} |
| `playwrightServerPssKb` | {'int': 4925} |
| `playwrightWorkerPssKb` | {'int': 4925} |
| `sandHostPssKb` | {'int': 4925} |
| `sessionSyncPssKb` | {'int': 4925} |
| `supervisorPssKb` | {'int': 4925} |
| `uaGovernorPssKb` | {'int': 4925} |
| `unrecognizedNodeProcesses` | {'int': 4925} |
| `unrecognizedNodePssKb` | {'int': 4925} |
| `webBotAuthPssKb` | {'int': 4925} |
| `windowRouterPssKb` | {'int': 4925} |
| `xfcePanelPssKb` | {'int': 4925} |
| `xvfbPssKb` | {'int': 4925} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1107} |
| `kind` | {'str': 1107} |
| `source` | {'str': 1107} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4925 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
