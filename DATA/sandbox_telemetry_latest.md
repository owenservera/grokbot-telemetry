# sandbox_telemetry_parse — 2026-12-16 00:25:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3115353 lines=6819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3038 |
| `process_role_sample` | 3038 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3038} |
| `chromeGpuPssKb` | {'int': 3038} |
| `chromeOtherPssKb` | {'int': 3038} |
| `chromeProcesses` | {'int': 3038} |
| `chromeProfiles` | {'int': 3038} |
| `chromeRendererMaxPssKb` | {'int': 3038} |
| `chromeRendererPssKb` | {'int': 3038} |
| `chromeRenderers` | {'int': 3038} |
| `chromeTabs` | {'int': 3038} |
| `chromeTabsProbedProfiles` | {'int': 3038} |
| `chromeUtilityPssKb` | {'int': 3038} |
| `desktopPssKb` | {'int': 3038} |
| `hostPssKb` | {'int': 3038} |
| `kind` | {'str': 3038} |
| `memAvailableKb` | {'int': 3038} |
| `memTotalKb` | {'int': 3038} |
| `otherPssKb` | {'int': 3038} |
| `processes` | {'int': 3038} |
| `pssFallbackProcesses` | {'int': 3038} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3038} |
| `boundedLogPssKb` | {'int': 3038} |
| `boxNodeOtherPssKb` | {'int': 3038} |
| `cookiePersistPssKb` | {'int': 3038} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3038} |
| `execDaemonWindowProcesses` | {'int': 3038} |
| `execDaemonWindowPssKb` | {'int': 3038} |
| `kind` | {'str': 3038} |
| `playwrightServerPssKb` | {'int': 3038} |
| `playwrightWorkerPssKb` | {'int': 3038} |
| `sandHostPssKb` | {'int': 3038} |
| `sessionSyncPssKb` | {'int': 3038} |
| `supervisorPssKb` | {'int': 3038} |
| `uaGovernorPssKb` | {'int': 3038} |
| `unrecognizedNodeProcesses` | {'int': 3038} |
| `unrecognizedNodePssKb` | {'int': 3038} |
| `webBotAuthPssKb` | {'int': 3038} |
| `windowRouterPssKb` | {'int': 3038} |
| `xfcePanelPssKb` | {'int': 3038} |
| `xvfbPssKb` | {'int': 3038} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3038 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
