# sandbox_telemetry_parse — 2026-12-16 19:45:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3958901 lines=8626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3860 |
| `process_role_sample` | 3860 |
| `store_fuse_start` | 896 |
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
| `chromeBrowserPssKb` | {'int': 3860} |
| `chromeGpuPssKb` | {'int': 3860} |
| `chromeOtherPssKb` | {'int': 3860} |
| `chromeProcesses` | {'int': 3860} |
| `chromeProfiles` | {'int': 3860} |
| `chromeRendererMaxPssKb` | {'int': 3860} |
| `chromeRendererPssKb` | {'int': 3860} |
| `chromeRenderers` | {'int': 3860} |
| `chromeTabs` | {'int': 3860} |
| `chromeTabsProbedProfiles` | {'int': 3860} |
| `chromeUtilityPssKb` | {'int': 3860} |
| `desktopPssKb` | {'int': 3860} |
| `hostPssKb` | {'int': 3860} |
| `kind` | {'str': 3860} |
| `memAvailableKb` | {'int': 3860} |
| `memTotalKb` | {'int': 3860} |
| `otherPssKb` | {'int': 3860} |
| `processes` | {'int': 3860} |
| `pssFallbackProcesses` | {'int': 3860} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3860} |
| `boundedLogPssKb` | {'int': 3860} |
| `boxNodeOtherPssKb` | {'int': 3860} |
| `cookiePersistPssKb` | {'int': 3860} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3860} |
| `execDaemonWindowProcesses` | {'int': 3860} |
| `execDaemonWindowPssKb` | {'int': 3860} |
| `kind` | {'str': 3860} |
| `playwrightServerPssKb` | {'int': 3860} |
| `playwrightWorkerPssKb` | {'int': 3860} |
| `sandHostPssKb` | {'int': 3860} |
| `sessionSyncPssKb` | {'int': 3860} |
| `supervisorPssKb` | {'int': 3860} |
| `uaGovernorPssKb` | {'int': 3860} |
| `unrecognizedNodeProcesses` | {'int': 3860} |
| `unrecognizedNodePssKb` | {'int': 3860} |
| `webBotAuthPssKb` | {'int': 3860} |
| `windowRouterPssKb` | {'int': 3860} |
| `xfcePanelPssKb` | {'int': 3860} |
| `xvfbPssKb` | {'int': 3860} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 896} |
| `kind` | {'str': 896} |
| `source` | {'str': 896} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3860 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
