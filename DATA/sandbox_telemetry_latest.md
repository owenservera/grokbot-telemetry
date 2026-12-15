# sandbox_telemetry_parse — 2026-12-15 21:37:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2991833 lines=6550
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2918 |
| `process_role_sample` | 2918 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2918} |
| `chromeGpuPssKb` | {'int': 2918} |
| `chromeOtherPssKb` | {'int': 2918} |
| `chromeProcesses` | {'int': 2918} |
| `chromeProfiles` | {'int': 2918} |
| `chromeRendererMaxPssKb` | {'int': 2918} |
| `chromeRendererPssKb` | {'int': 2918} |
| `chromeRenderers` | {'int': 2918} |
| `chromeTabs` | {'int': 2918} |
| `chromeTabsProbedProfiles` | {'int': 2918} |
| `chromeUtilityPssKb` | {'int': 2918} |
| `desktopPssKb` | {'int': 2918} |
| `hostPssKb` | {'int': 2918} |
| `kind` | {'str': 2918} |
| `memAvailableKb` | {'int': 2918} |
| `memTotalKb` | {'int': 2918} |
| `otherPssKb` | {'int': 2918} |
| `processes` | {'int': 2918} |
| `pssFallbackProcesses` | {'int': 2918} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2918} |
| `boundedLogPssKb` | {'int': 2918} |
| `boxNodeOtherPssKb` | {'int': 2918} |
| `cookiePersistPssKb` | {'int': 2918} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2918} |
| `execDaemonWindowProcesses` | {'int': 2918} |
| `execDaemonWindowPssKb` | {'int': 2918} |
| `kind` | {'str': 2918} |
| `playwrightServerPssKb` | {'int': 2918} |
| `playwrightWorkerPssKb` | {'int': 2918} |
| `sandHostPssKb` | {'int': 2918} |
| `sessionSyncPssKb` | {'int': 2918} |
| `supervisorPssKb` | {'int': 2918} |
| `uaGovernorPssKb` | {'int': 2918} |
| `unrecognizedNodeProcesses` | {'int': 2918} |
| `unrecognizedNodePssKb` | {'int': 2918} |
| `webBotAuthPssKb` | {'int': 2918} |
| `windowRouterPssKb` | {'int': 2918} |
| `xfcePanelPssKb` | {'int': 2918} |
| `xvfbPssKb` | {'int': 2918} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2918 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
