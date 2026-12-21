# sandbox_telemetry_parse — 2026-12-21 17:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6765984 lines=14675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6601 |
| `process_role_sample` | 6601 |
| `store_fuse_start` | 1461 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6601} |
| `chromeGpuPssKb` | {'int': 6601} |
| `chromeOtherPssKb` | {'int': 6601} |
| `chromeProcesses` | {'int': 6601} |
| `chromeProfiles` | {'int': 6601} |
| `chromeRendererMaxPssKb` | {'int': 6601} |
| `chromeRendererPssKb` | {'int': 6601} |
| `chromeRenderers` | {'int': 6601} |
| `chromeTabs` | {'int': 6601} |
| `chromeTabsProbedProfiles` | {'int': 6601} |
| `chromeUtilityPssKb` | {'int': 6601} |
| `desktopPssKb` | {'int': 6601} |
| `hostPssKb` | {'int': 6601} |
| `kind` | {'str': 6601} |
| `memAvailableKb` | {'int': 6601} |
| `memTotalKb` | {'int': 6601} |
| `otherPssKb` | {'int': 6601} |
| `processes` | {'int': 6601} |
| `pssFallbackProcesses` | {'int': 6601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6601} |
| `boundedLogPssKb` | {'int': 6601} |
| `boxNodeOtherPssKb` | {'int': 6601} |
| `cookiePersistPssKb` | {'int': 6601} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6601} |
| `execDaemonWindowProcesses` | {'int': 6601} |
| `execDaemonWindowPssKb` | {'int': 6601} |
| `kind` | {'str': 6601} |
| `playwrightServerPssKb` | {'int': 6601} |
| `playwrightWorkerPssKb` | {'int': 6601} |
| `sandHostPssKb` | {'int': 6601} |
| `sessionSyncPssKb` | {'int': 6601} |
| `supervisorPssKb` | {'int': 6601} |
| `uaGovernorPssKb` | {'int': 6601} |
| `unrecognizedNodeProcesses` | {'int': 6601} |
| `unrecognizedNodePssKb` | {'int': 6601} |
| `webBotAuthPssKb` | {'int': 6601} |
| `windowRouterPssKb` | {'int': 6601} |
| `xfcePanelPssKb` | {'int': 6601} |
| `xvfbPssKb` | {'int': 6601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1461} |
| `kind` | {'str': 1461} |
| `source` | {'str': 1461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
