# sandbox_telemetry_parse — 2026-12-18 16:46:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5967379 lines=12947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5820 |
| `process_role_sample` | 5820 |
| `store_fuse_start` | 1297 |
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
| `chromeBrowserPssKb` | {'int': 5820} |
| `chromeGpuPssKb` | {'int': 5820} |
| `chromeOtherPssKb` | {'int': 5820} |
| `chromeProcesses` | {'int': 5820} |
| `chromeProfiles` | {'int': 5820} |
| `chromeRendererMaxPssKb` | {'int': 5820} |
| `chromeRendererPssKb` | {'int': 5820} |
| `chromeRenderers` | {'int': 5820} |
| `chromeTabs` | {'int': 5820} |
| `chromeTabsProbedProfiles` | {'int': 5820} |
| `chromeUtilityPssKb` | {'int': 5820} |
| `desktopPssKb` | {'int': 5820} |
| `hostPssKb` | {'int': 5820} |
| `kind` | {'str': 5820} |
| `memAvailableKb` | {'int': 5820} |
| `memTotalKb` | {'int': 5820} |
| `otherPssKb` | {'int': 5820} |
| `processes` | {'int': 5820} |
| `pssFallbackProcesses` | {'int': 5820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5820} |
| `boundedLogPssKb` | {'int': 5820} |
| `boxNodeOtherPssKb` | {'int': 5820} |
| `cookiePersistPssKb` | {'int': 5820} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5820} |
| `execDaemonWindowProcesses` | {'int': 5820} |
| `execDaemonWindowPssKb` | {'int': 5820} |
| `kind` | {'str': 5820} |
| `playwrightServerPssKb` | {'int': 5820} |
| `playwrightWorkerPssKb` | {'int': 5820} |
| `sandHostPssKb` | {'int': 5820} |
| `sessionSyncPssKb` | {'int': 5820} |
| `supervisorPssKb` | {'int': 5820} |
| `uaGovernorPssKb` | {'int': 5820} |
| `unrecognizedNodeProcesses` | {'int': 5820} |
| `unrecognizedNodePssKb` | {'int': 5820} |
| `webBotAuthPssKb` | {'int': 5820} |
| `windowRouterPssKb` | {'int': 5820} |
| `xfcePanelPssKb` | {'int': 5820} |
| `xvfbPssKb` | {'int': 5820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1297} |
| `kind` | {'str': 1297} |
| `source` | {'str': 1297} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
