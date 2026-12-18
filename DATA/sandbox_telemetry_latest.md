# sandbox_telemetry_parse — 2026-12-18 18:40:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6045512 lines=13120
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5896 |
| `process_role_sample` | 5896 |
| `store_fuse_start` | 1318 |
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
| `chromeBrowserPssKb` | {'int': 5896} |
| `chromeGpuPssKb` | {'int': 5896} |
| `chromeOtherPssKb` | {'int': 5896} |
| `chromeProcesses` | {'int': 5896} |
| `chromeProfiles` | {'int': 5896} |
| `chromeRendererMaxPssKb` | {'int': 5896} |
| `chromeRendererPssKb` | {'int': 5896} |
| `chromeRenderers` | {'int': 5896} |
| `chromeTabs` | {'int': 5896} |
| `chromeTabsProbedProfiles` | {'int': 5896} |
| `chromeUtilityPssKb` | {'int': 5896} |
| `desktopPssKb` | {'int': 5896} |
| `hostPssKb` | {'int': 5896} |
| `kind` | {'str': 5896} |
| `memAvailableKb` | {'int': 5896} |
| `memTotalKb` | {'int': 5896} |
| `otherPssKb` | {'int': 5896} |
| `processes` | {'int': 5896} |
| `pssFallbackProcesses` | {'int': 5896} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5896} |
| `boundedLogPssKb` | {'int': 5896} |
| `boxNodeOtherPssKb` | {'int': 5896} |
| `cookiePersistPssKb` | {'int': 5896} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5896} |
| `execDaemonWindowProcesses` | {'int': 5896} |
| `execDaemonWindowPssKb` | {'int': 5896} |
| `kind` | {'str': 5896} |
| `playwrightServerPssKb` | {'int': 5896} |
| `playwrightWorkerPssKb` | {'int': 5896} |
| `sandHostPssKb` | {'int': 5896} |
| `sessionSyncPssKb` | {'int': 5896} |
| `supervisorPssKb` | {'int': 5896} |
| `uaGovernorPssKb` | {'int': 5896} |
| `unrecognizedNodeProcesses` | {'int': 5896} |
| `unrecognizedNodePssKb` | {'int': 5896} |
| `webBotAuthPssKb` | {'int': 5896} |
| `windowRouterPssKb` | {'int': 5896} |
| `xfcePanelPssKb` | {'int': 5896} |
| `xvfbPssKb` | {'int': 5896} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1318} |
| `kind` | {'str': 1318} |
| `source` | {'str': 1318} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5896 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
