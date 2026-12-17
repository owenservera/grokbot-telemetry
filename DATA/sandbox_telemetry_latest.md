# sandbox_telemetry_parse — 2026-12-17 06:54:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4473020 lines=9728
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4361 |
| `process_role_sample` | 4361 |
| `store_fuse_start` | 996 |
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
| `chromeBrowserPssKb` | {'int': 4361} |
| `chromeGpuPssKb` | {'int': 4361} |
| `chromeOtherPssKb` | {'int': 4361} |
| `chromeProcesses` | {'int': 4361} |
| `chromeProfiles` | {'int': 4361} |
| `chromeRendererMaxPssKb` | {'int': 4361} |
| `chromeRendererPssKb` | {'int': 4361} |
| `chromeRenderers` | {'int': 4361} |
| `chromeTabs` | {'int': 4361} |
| `chromeTabsProbedProfiles` | {'int': 4361} |
| `chromeUtilityPssKb` | {'int': 4361} |
| `desktopPssKb` | {'int': 4361} |
| `hostPssKb` | {'int': 4361} |
| `kind` | {'str': 4361} |
| `memAvailableKb` | {'int': 4361} |
| `memTotalKb` | {'int': 4361} |
| `otherPssKb` | {'int': 4361} |
| `processes` | {'int': 4361} |
| `pssFallbackProcesses` | {'int': 4361} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4361} |
| `boundedLogPssKb` | {'int': 4361} |
| `boxNodeOtherPssKb` | {'int': 4361} |
| `cookiePersistPssKb` | {'int': 4361} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4361} |
| `execDaemonWindowProcesses` | {'int': 4361} |
| `execDaemonWindowPssKb` | {'int': 4361} |
| `kind` | {'str': 4361} |
| `playwrightServerPssKb` | {'int': 4361} |
| `playwrightWorkerPssKb` | {'int': 4361} |
| `sandHostPssKb` | {'int': 4361} |
| `sessionSyncPssKb` | {'int': 4361} |
| `supervisorPssKb` | {'int': 4361} |
| `uaGovernorPssKb` | {'int': 4361} |
| `unrecognizedNodeProcesses` | {'int': 4361} |
| `unrecognizedNodePssKb` | {'int': 4361} |
| `webBotAuthPssKb` | {'int': 4361} |
| `windowRouterPssKb` | {'int': 4361} |
| `xfcePanelPssKb` | {'int': 4361} |
| `xvfbPssKb` | {'int': 4361} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 996} |
| `kind` | {'str': 996} |
| `source` | {'str': 996} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4361 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
