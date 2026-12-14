# sandbox_telemetry_parse — 2026-12-14 14:47:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1655559 lines=3660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1617 |
| `process_role_sample` | 1617 |
| `store_fuse_start` | 418 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1617} |
| `chromeGpuPssKb` | {'int': 1617} |
| `chromeOtherPssKb` | {'int': 1617} |
| `chromeProcesses` | {'int': 1617} |
| `chromeProfiles` | {'int': 1617} |
| `chromeRendererMaxPssKb` | {'int': 1617} |
| `chromeRendererPssKb` | {'int': 1617} |
| `chromeRenderers` | {'int': 1617} |
| `chromeTabs` | {'int': 1617} |
| `chromeTabsProbedProfiles` | {'int': 1617} |
| `chromeUtilityPssKb` | {'int': 1617} |
| `desktopPssKb` | {'int': 1617} |
| `hostPssKb` | {'int': 1617} |
| `kind` | {'str': 1617} |
| `memAvailableKb` | {'int': 1617} |
| `memTotalKb` | {'int': 1617} |
| `otherPssKb` | {'int': 1617} |
| `processes` | {'int': 1617} |
| `pssFallbackProcesses` | {'int': 1617} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1617} |
| `boundedLogPssKb` | {'int': 1617} |
| `boxNodeOtherPssKb` | {'int': 1617} |
| `cookiePersistPssKb` | {'int': 1617} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1617} |
| `execDaemonWindowProcesses` | {'int': 1617} |
| `execDaemonWindowPssKb` | {'int': 1617} |
| `kind` | {'str': 1617} |
| `playwrightServerPssKb` | {'int': 1617} |
| `playwrightWorkerPssKb` | {'int': 1617} |
| `sandHostPssKb` | {'int': 1617} |
| `sessionSyncPssKb` | {'int': 1617} |
| `supervisorPssKb` | {'int': 1617} |
| `uaGovernorPssKb` | {'int': 1617} |
| `unrecognizedNodeProcesses` | {'int': 1617} |
| `unrecognizedNodePssKb` | {'int': 1617} |
| `webBotAuthPssKb` | {'int': 1617} |
| `windowRouterPssKb` | {'int': 1617} |
| `xfcePanelPssKb` | {'int': 1617} |
| `xvfbPssKb` | {'int': 1617} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 418} |
| `kind` | {'str': 418} |
| `source` | {'str': 418} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1617 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
