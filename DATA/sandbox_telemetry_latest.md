# sandbox_telemetry_parse — 2026-12-18 05:47:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5509051 lines=11949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5372 |
| `process_role_sample` | 5372 |
| `store_fuse_start` | 1195 |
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
| `chromeBrowserPssKb` | {'int': 5372} |
| `chromeGpuPssKb` | {'int': 5372} |
| `chromeOtherPssKb` | {'int': 5372} |
| `chromeProcesses` | {'int': 5372} |
| `chromeProfiles` | {'int': 5372} |
| `chromeRendererMaxPssKb` | {'int': 5372} |
| `chromeRendererPssKb` | {'int': 5372} |
| `chromeRenderers` | {'int': 5372} |
| `chromeTabs` | {'int': 5372} |
| `chromeTabsProbedProfiles` | {'int': 5372} |
| `chromeUtilityPssKb` | {'int': 5372} |
| `desktopPssKb` | {'int': 5372} |
| `hostPssKb` | {'int': 5372} |
| `kind` | {'str': 5372} |
| `memAvailableKb` | {'int': 5372} |
| `memTotalKb` | {'int': 5372} |
| `otherPssKb` | {'int': 5372} |
| `processes` | {'int': 5372} |
| `pssFallbackProcesses` | {'int': 5372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5372} |
| `boundedLogPssKb` | {'int': 5372} |
| `boxNodeOtherPssKb` | {'int': 5372} |
| `cookiePersistPssKb` | {'int': 5372} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5372} |
| `execDaemonWindowProcesses` | {'int': 5372} |
| `execDaemonWindowPssKb` | {'int': 5372} |
| `kind` | {'str': 5372} |
| `playwrightServerPssKb` | {'int': 5372} |
| `playwrightWorkerPssKb` | {'int': 5372} |
| `sandHostPssKb` | {'int': 5372} |
| `sessionSyncPssKb` | {'int': 5372} |
| `supervisorPssKb` | {'int': 5372} |
| `uaGovernorPssKb` | {'int': 5372} |
| `unrecognizedNodeProcesses` | {'int': 5372} |
| `unrecognizedNodePssKb` | {'int': 5372} |
| `webBotAuthPssKb` | {'int': 5372} |
| `windowRouterPssKb` | {'int': 5372} |
| `xfcePanelPssKb` | {'int': 5372} |
| `xvfbPssKb` | {'int': 5372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1195} |
| `kind` | {'str': 1195} |
| `source` | {'str': 1195} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
