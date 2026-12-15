# sandbox_telemetry_parse — 2026-12-15 21:25:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2980701 lines=6528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2907 |
| `process_role_sample` | 2907 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2907} |
| `chromeGpuPssKb` | {'int': 2907} |
| `chromeOtherPssKb` | {'int': 2907} |
| `chromeProcesses` | {'int': 2907} |
| `chromeProfiles` | {'int': 2907} |
| `chromeRendererMaxPssKb` | {'int': 2907} |
| `chromeRendererPssKb` | {'int': 2907} |
| `chromeRenderers` | {'int': 2907} |
| `chromeTabs` | {'int': 2907} |
| `chromeTabsProbedProfiles` | {'int': 2907} |
| `chromeUtilityPssKb` | {'int': 2907} |
| `desktopPssKb` | {'int': 2907} |
| `hostPssKb` | {'int': 2907} |
| `kind` | {'str': 2907} |
| `memAvailableKb` | {'int': 2907} |
| `memTotalKb` | {'int': 2907} |
| `otherPssKb` | {'int': 2907} |
| `processes` | {'int': 2907} |
| `pssFallbackProcesses` | {'int': 2907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2907} |
| `boundedLogPssKb` | {'int': 2907} |
| `boxNodeOtherPssKb` | {'int': 2907} |
| `cookiePersistPssKb` | {'int': 2907} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2907} |
| `execDaemonWindowProcesses` | {'int': 2907} |
| `execDaemonWindowPssKb` | {'int': 2907} |
| `kind` | {'str': 2907} |
| `playwrightServerPssKb` | {'int': 2907} |
| `playwrightWorkerPssKb` | {'int': 2907} |
| `sandHostPssKb` | {'int': 2907} |
| `sessionSyncPssKb` | {'int': 2907} |
| `supervisorPssKb` | {'int': 2907} |
| `uaGovernorPssKb` | {'int': 2907} |
| `unrecognizedNodeProcesses` | {'int': 2907} |
| `unrecognizedNodePssKb` | {'int': 2907} |
| `webBotAuthPssKb` | {'int': 2907} |
| `windowRouterPssKb` | {'int': 2907} |
| `xfcePanelPssKb` | {'int': 2907} |
| `xvfbPssKb` | {'int': 2907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
