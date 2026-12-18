# sandbox_telemetry_parse — 2026-12-18 23:34:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6252892 lines=13569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6099 |
| `process_role_sample` | 6099 |
| `store_fuse_start` | 1361 |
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
| `chromeBrowserPssKb` | {'int': 6099} |
| `chromeGpuPssKb` | {'int': 6099} |
| `chromeOtherPssKb` | {'int': 6099} |
| `chromeProcesses` | {'int': 6099} |
| `chromeProfiles` | {'int': 6099} |
| `chromeRendererMaxPssKb` | {'int': 6099} |
| `chromeRendererPssKb` | {'int': 6099} |
| `chromeRenderers` | {'int': 6099} |
| `chromeTabs` | {'int': 6099} |
| `chromeTabsProbedProfiles` | {'int': 6099} |
| `chromeUtilityPssKb` | {'int': 6099} |
| `desktopPssKb` | {'int': 6099} |
| `hostPssKb` | {'int': 6099} |
| `kind` | {'str': 6099} |
| `memAvailableKb` | {'int': 6099} |
| `memTotalKb` | {'int': 6099} |
| `otherPssKb` | {'int': 6099} |
| `processes` | {'int': 6099} |
| `pssFallbackProcesses` | {'int': 6099} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6099} |
| `boundedLogPssKb` | {'int': 6099} |
| `boxNodeOtherPssKb` | {'int': 6099} |
| `cookiePersistPssKb` | {'int': 6099} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6099} |
| `execDaemonWindowProcesses` | {'int': 6099} |
| `execDaemonWindowPssKb` | {'int': 6099} |
| `kind` | {'str': 6099} |
| `playwrightServerPssKb` | {'int': 6099} |
| `playwrightWorkerPssKb` | {'int': 6099} |
| `sandHostPssKb` | {'int': 6099} |
| `sessionSyncPssKb` | {'int': 6099} |
| `supervisorPssKb` | {'int': 6099} |
| `uaGovernorPssKb` | {'int': 6099} |
| `unrecognizedNodeProcesses` | {'int': 6099} |
| `unrecognizedNodePssKb` | {'int': 6099} |
| `webBotAuthPssKb` | {'int': 6099} |
| `windowRouterPssKb` | {'int': 6099} |
| `xfcePanelPssKb` | {'int': 6099} |
| `xvfbPssKb` | {'int': 6099} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1361} |
| `kind` | {'str': 1361} |
| `source` | {'str': 1361} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6099 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
