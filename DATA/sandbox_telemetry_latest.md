# sandbox_telemetry_parse — 2026-12-18 15:43:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5923243 lines=12849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5777 |
| `process_role_sample` | 5777 |
| `store_fuse_start` | 1285 |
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
| `chromeBrowserPssKb` | {'int': 5777} |
| `chromeGpuPssKb` | {'int': 5777} |
| `chromeOtherPssKb` | {'int': 5777} |
| `chromeProcesses` | {'int': 5777} |
| `chromeProfiles` | {'int': 5777} |
| `chromeRendererMaxPssKb` | {'int': 5777} |
| `chromeRendererPssKb` | {'int': 5777} |
| `chromeRenderers` | {'int': 5777} |
| `chromeTabs` | {'int': 5777} |
| `chromeTabsProbedProfiles` | {'int': 5777} |
| `chromeUtilityPssKb` | {'int': 5777} |
| `desktopPssKb` | {'int': 5777} |
| `hostPssKb` | {'int': 5777} |
| `kind` | {'str': 5777} |
| `memAvailableKb` | {'int': 5777} |
| `memTotalKb` | {'int': 5777} |
| `otherPssKb` | {'int': 5777} |
| `processes` | {'int': 5777} |
| `pssFallbackProcesses` | {'int': 5777} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5777} |
| `boundedLogPssKb` | {'int': 5777} |
| `boxNodeOtherPssKb` | {'int': 5777} |
| `cookiePersistPssKb` | {'int': 5777} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5777} |
| `execDaemonWindowProcesses` | {'int': 5777} |
| `execDaemonWindowPssKb` | {'int': 5777} |
| `kind` | {'str': 5777} |
| `playwrightServerPssKb` | {'int': 5777} |
| `playwrightWorkerPssKb` | {'int': 5777} |
| `sandHostPssKb` | {'int': 5777} |
| `sessionSyncPssKb` | {'int': 5777} |
| `supervisorPssKb` | {'int': 5777} |
| `uaGovernorPssKb` | {'int': 5777} |
| `unrecognizedNodeProcesses` | {'int': 5777} |
| `unrecognizedNodePssKb` | {'int': 5777} |
| `webBotAuthPssKb` | {'int': 5777} |
| `windowRouterPssKb` | {'int': 5777} |
| `xfcePanelPssKb` | {'int': 5777} |
| `xvfbPssKb` | {'int': 5777} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1285} |
| `kind` | {'str': 1285} |
| `source` | {'str': 1285} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5777 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
