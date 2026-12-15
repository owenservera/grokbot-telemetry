# sandbox_telemetry_parse — 2026-12-15 08:40:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2422696 lines=5319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2364 |
| `process_role_sample` | 2364 |
| `store_fuse_start` | 583 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2364} |
| `chromeGpuPssKb` | {'int': 2364} |
| `chromeOtherPssKb` | {'int': 2364} |
| `chromeProcesses` | {'int': 2364} |
| `chromeProfiles` | {'int': 2364} |
| `chromeRendererMaxPssKb` | {'int': 2364} |
| `chromeRendererPssKb` | {'int': 2364} |
| `chromeRenderers` | {'int': 2364} |
| `chromeTabs` | {'int': 2364} |
| `chromeTabsProbedProfiles` | {'int': 2364} |
| `chromeUtilityPssKb` | {'int': 2364} |
| `desktopPssKb` | {'int': 2364} |
| `hostPssKb` | {'int': 2364} |
| `kind` | {'str': 2364} |
| `memAvailableKb` | {'int': 2364} |
| `memTotalKb` | {'int': 2364} |
| `otherPssKb` | {'int': 2364} |
| `processes` | {'int': 2364} |
| `pssFallbackProcesses` | {'int': 2364} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2364} |
| `boundedLogPssKb` | {'int': 2364} |
| `boxNodeOtherPssKb` | {'int': 2364} |
| `cookiePersistPssKb` | {'int': 2364} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2364} |
| `execDaemonWindowProcesses` | {'int': 2364} |
| `execDaemonWindowPssKb` | {'int': 2364} |
| `kind` | {'str': 2364} |
| `playwrightServerPssKb` | {'int': 2364} |
| `playwrightWorkerPssKb` | {'int': 2364} |
| `sandHostPssKb` | {'int': 2364} |
| `sessionSyncPssKb` | {'int': 2364} |
| `supervisorPssKb` | {'int': 2364} |
| `uaGovernorPssKb` | {'int': 2364} |
| `unrecognizedNodeProcesses` | {'int': 2364} |
| `unrecognizedNodePssKb` | {'int': 2364} |
| `webBotAuthPssKb` | {'int': 2364} |
| `windowRouterPssKb` | {'int': 2364} |
| `xfcePanelPssKb` | {'int': 2364} |
| `xvfbPssKb` | {'int': 2364} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 583} |
| `kind` | {'str': 583} |
| `source` | {'str': 583} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2364 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
