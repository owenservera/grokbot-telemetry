# sandbox_telemetry_parse — 2026-12-16 09:29:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3498973 lines=7650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3411 |
| `process_role_sample` | 3411 |
| `store_fuse_start` | 818 |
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
| `chromeBrowserPssKb` | {'int': 3411} |
| `chromeGpuPssKb` | {'int': 3411} |
| `chromeOtherPssKb` | {'int': 3411} |
| `chromeProcesses` | {'int': 3411} |
| `chromeProfiles` | {'int': 3411} |
| `chromeRendererMaxPssKb` | {'int': 3411} |
| `chromeRendererPssKb` | {'int': 3411} |
| `chromeRenderers` | {'int': 3411} |
| `chromeTabs` | {'int': 3411} |
| `chromeTabsProbedProfiles` | {'int': 3411} |
| `chromeUtilityPssKb` | {'int': 3411} |
| `desktopPssKb` | {'int': 3411} |
| `hostPssKb` | {'int': 3411} |
| `kind` | {'str': 3411} |
| `memAvailableKb` | {'int': 3411} |
| `memTotalKb` | {'int': 3411} |
| `otherPssKb` | {'int': 3411} |
| `processes` | {'int': 3411} |
| `pssFallbackProcesses` | {'int': 3411} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3411} |
| `boundedLogPssKb` | {'int': 3411} |
| `boxNodeOtherPssKb` | {'int': 3411} |
| `cookiePersistPssKb` | {'int': 3411} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3411} |
| `execDaemonWindowProcesses` | {'int': 3411} |
| `execDaemonWindowPssKb` | {'int': 3411} |
| `kind` | {'str': 3411} |
| `playwrightServerPssKb` | {'int': 3411} |
| `playwrightWorkerPssKb` | {'int': 3411} |
| `sandHostPssKb` | {'int': 3411} |
| `sessionSyncPssKb` | {'int': 3411} |
| `supervisorPssKb` | {'int': 3411} |
| `uaGovernorPssKb` | {'int': 3411} |
| `unrecognizedNodeProcesses` | {'int': 3411} |
| `unrecognizedNodePssKb` | {'int': 3411} |
| `webBotAuthPssKb` | {'int': 3411} |
| `windowRouterPssKb` | {'int': 3411} |
| `xfcePanelPssKb` | {'int': 3411} |
| `xvfbPssKb` | {'int': 3411} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 818} |
| `kind` | {'str': 818} |
| `source` | {'str': 818} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3411 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
