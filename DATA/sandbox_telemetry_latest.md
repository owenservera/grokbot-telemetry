# sandbox_telemetry_parse — 2026-12-19 05:44:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6517490 lines=14142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6358 |
| `process_role_sample` | 6358 |
| `store_fuse_start` | 1416 |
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
| `chromeBrowserPssKb` | {'int': 6358} |
| `chromeGpuPssKb` | {'int': 6358} |
| `chromeOtherPssKb` | {'int': 6358} |
| `chromeProcesses` | {'int': 6358} |
| `chromeProfiles` | {'int': 6358} |
| `chromeRendererMaxPssKb` | {'int': 6358} |
| `chromeRendererPssKb` | {'int': 6358} |
| `chromeRenderers` | {'int': 6358} |
| `chromeTabs` | {'int': 6358} |
| `chromeTabsProbedProfiles` | {'int': 6358} |
| `chromeUtilityPssKb` | {'int': 6358} |
| `desktopPssKb` | {'int': 6358} |
| `hostPssKb` | {'int': 6358} |
| `kind` | {'str': 6358} |
| `memAvailableKb` | {'int': 6358} |
| `memTotalKb` | {'int': 6358} |
| `otherPssKb` | {'int': 6358} |
| `processes` | {'int': 6358} |
| `pssFallbackProcesses` | {'int': 6358} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6358} |
| `boundedLogPssKb` | {'int': 6358} |
| `boxNodeOtherPssKb` | {'int': 6358} |
| `cookiePersistPssKb` | {'int': 6358} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6358} |
| `execDaemonWindowProcesses` | {'int': 6358} |
| `execDaemonWindowPssKb` | {'int': 6358} |
| `kind` | {'str': 6358} |
| `playwrightServerPssKb` | {'int': 6358} |
| `playwrightWorkerPssKb` | {'int': 6358} |
| `sandHostPssKb` | {'int': 6358} |
| `sessionSyncPssKb` | {'int': 6358} |
| `supervisorPssKb` | {'int': 6358} |
| `uaGovernorPssKb` | {'int': 6358} |
| `unrecognizedNodeProcesses` | {'int': 6358} |
| `unrecognizedNodePssKb` | {'int': 6358} |
| `webBotAuthPssKb` | {'int': 6358} |
| `windowRouterPssKb` | {'int': 6358} |
| `xfcePanelPssKb` | {'int': 6358} |
| `xvfbPssKb` | {'int': 6358} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1416} |
| `kind` | {'str': 1416} |
| `source` | {'str': 1416} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6358 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
