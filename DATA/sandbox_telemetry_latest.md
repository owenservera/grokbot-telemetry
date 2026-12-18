# sandbox_telemetry_parse — 2026-12-18 06:55:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5555280 lines=12052
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5417 |
| `process_role_sample` | 5417 |
| `store_fuse_start` | 1208 |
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
| `chromeBrowserPssKb` | {'int': 5417} |
| `chromeGpuPssKb` | {'int': 5417} |
| `chromeOtherPssKb` | {'int': 5417} |
| `chromeProcesses` | {'int': 5417} |
| `chromeProfiles` | {'int': 5417} |
| `chromeRendererMaxPssKb` | {'int': 5417} |
| `chromeRendererPssKb` | {'int': 5417} |
| `chromeRenderers` | {'int': 5417} |
| `chromeTabs` | {'int': 5417} |
| `chromeTabsProbedProfiles` | {'int': 5417} |
| `chromeUtilityPssKb` | {'int': 5417} |
| `desktopPssKb` | {'int': 5417} |
| `hostPssKb` | {'int': 5417} |
| `kind` | {'str': 5417} |
| `memAvailableKb` | {'int': 5417} |
| `memTotalKb` | {'int': 5417} |
| `otherPssKb` | {'int': 5417} |
| `processes` | {'int': 5417} |
| `pssFallbackProcesses` | {'int': 5417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5417} |
| `boundedLogPssKb` | {'int': 5417} |
| `boxNodeOtherPssKb` | {'int': 5417} |
| `cookiePersistPssKb` | {'int': 5417} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5417} |
| `execDaemonWindowProcesses` | {'int': 5417} |
| `execDaemonWindowPssKb` | {'int': 5417} |
| `kind` | {'str': 5417} |
| `playwrightServerPssKb` | {'int': 5417} |
| `playwrightWorkerPssKb` | {'int': 5417} |
| `sandHostPssKb` | {'int': 5417} |
| `sessionSyncPssKb` | {'int': 5417} |
| `supervisorPssKb` | {'int': 5417} |
| `uaGovernorPssKb` | {'int': 5417} |
| `unrecognizedNodeProcesses` | {'int': 5417} |
| `unrecognizedNodePssKb` | {'int': 5417} |
| `webBotAuthPssKb` | {'int': 5417} |
| `windowRouterPssKb` | {'int': 5417} |
| `xfcePanelPssKb` | {'int': 5417} |
| `xvfbPssKb` | {'int': 5417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1208} |
| `kind` | {'str': 1208} |
| `source` | {'str': 1208} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
