# sandbox_telemetry_parse — 2026-12-15 22:22:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3023713 lines=6619
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2949 |
| `process_role_sample` | 2949 |
| `store_fuse_start` | 711 |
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
| `chromeBrowserPssKb` | {'int': 2949} |
| `chromeGpuPssKb` | {'int': 2949} |
| `chromeOtherPssKb` | {'int': 2949} |
| `chromeProcesses` | {'int': 2949} |
| `chromeProfiles` | {'int': 2949} |
| `chromeRendererMaxPssKb` | {'int': 2949} |
| `chromeRendererPssKb` | {'int': 2949} |
| `chromeRenderers` | {'int': 2949} |
| `chromeTabs` | {'int': 2949} |
| `chromeTabsProbedProfiles` | {'int': 2949} |
| `chromeUtilityPssKb` | {'int': 2949} |
| `desktopPssKb` | {'int': 2949} |
| `hostPssKb` | {'int': 2949} |
| `kind` | {'str': 2949} |
| `memAvailableKb` | {'int': 2949} |
| `memTotalKb` | {'int': 2949} |
| `otherPssKb` | {'int': 2949} |
| `processes` | {'int': 2949} |
| `pssFallbackProcesses` | {'int': 2949} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2949} |
| `boundedLogPssKb` | {'int': 2949} |
| `boxNodeOtherPssKb` | {'int': 2949} |
| `cookiePersistPssKb` | {'int': 2949} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2949} |
| `execDaemonWindowProcesses` | {'int': 2949} |
| `execDaemonWindowPssKb` | {'int': 2949} |
| `kind` | {'str': 2949} |
| `playwrightServerPssKb` | {'int': 2949} |
| `playwrightWorkerPssKb` | {'int': 2949} |
| `sandHostPssKb` | {'int': 2949} |
| `sessionSyncPssKb` | {'int': 2949} |
| `supervisorPssKb` | {'int': 2949} |
| `uaGovernorPssKb` | {'int': 2949} |
| `unrecognizedNodeProcesses` | {'int': 2949} |
| `unrecognizedNodePssKb` | {'int': 2949} |
| `webBotAuthPssKb` | {'int': 2949} |
| `windowRouterPssKb` | {'int': 2949} |
| `xfcePanelPssKb` | {'int': 2949} |
| `xvfbPssKb` | {'int': 2949} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 711} |
| `kind` | {'str': 711} |
| `source` | {'str': 711} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2949 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
