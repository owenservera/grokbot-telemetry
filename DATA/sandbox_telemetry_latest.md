# sandbox_telemetry_parse — 2026-12-17 07:17:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4491439 lines=9767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4379 |
| `process_role_sample` | 4379 |
| `store_fuse_start` | 999 |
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
| `chromeBrowserPssKb` | {'int': 4379} |
| `chromeGpuPssKb` | {'int': 4379} |
| `chromeOtherPssKb` | {'int': 4379} |
| `chromeProcesses` | {'int': 4379} |
| `chromeProfiles` | {'int': 4379} |
| `chromeRendererMaxPssKb` | {'int': 4379} |
| `chromeRendererPssKb` | {'int': 4379} |
| `chromeRenderers` | {'int': 4379} |
| `chromeTabs` | {'int': 4379} |
| `chromeTabsProbedProfiles` | {'int': 4379} |
| `chromeUtilityPssKb` | {'int': 4379} |
| `desktopPssKb` | {'int': 4379} |
| `hostPssKb` | {'int': 4379} |
| `kind` | {'str': 4379} |
| `memAvailableKb` | {'int': 4379} |
| `memTotalKb` | {'int': 4379} |
| `otherPssKb` | {'int': 4379} |
| `processes` | {'int': 4379} |
| `pssFallbackProcesses` | {'int': 4379} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4379} |
| `boundedLogPssKb` | {'int': 4379} |
| `boxNodeOtherPssKb` | {'int': 4379} |
| `cookiePersistPssKb` | {'int': 4379} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4379} |
| `execDaemonWindowProcesses` | {'int': 4379} |
| `execDaemonWindowPssKb` | {'int': 4379} |
| `kind` | {'str': 4379} |
| `playwrightServerPssKb` | {'int': 4379} |
| `playwrightWorkerPssKb` | {'int': 4379} |
| `sandHostPssKb` | {'int': 4379} |
| `sessionSyncPssKb` | {'int': 4379} |
| `supervisorPssKb` | {'int': 4379} |
| `uaGovernorPssKb` | {'int': 4379} |
| `unrecognizedNodeProcesses` | {'int': 4379} |
| `unrecognizedNodePssKb` | {'int': 4379} |
| `webBotAuthPssKb` | {'int': 4379} |
| `windowRouterPssKb` | {'int': 4379} |
| `xfcePanelPssKb` | {'int': 4379} |
| `xvfbPssKb` | {'int': 4379} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 999} |
| `kind` | {'str': 999} |
| `source` | {'str': 999} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4379 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
