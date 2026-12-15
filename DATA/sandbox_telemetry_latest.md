# sandbox_telemetry_parse — 2026-12-15 08:51:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2428904 lines=5333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2370 |
| `process_role_sample` | 2370 |
| `store_fuse_start` | 585 |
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
| `chromeBrowserPssKb` | {'int': 2370} |
| `chromeGpuPssKb` | {'int': 2370} |
| `chromeOtherPssKb` | {'int': 2370} |
| `chromeProcesses` | {'int': 2370} |
| `chromeProfiles` | {'int': 2370} |
| `chromeRendererMaxPssKb` | {'int': 2370} |
| `chromeRendererPssKb` | {'int': 2370} |
| `chromeRenderers` | {'int': 2370} |
| `chromeTabs` | {'int': 2370} |
| `chromeTabsProbedProfiles` | {'int': 2370} |
| `chromeUtilityPssKb` | {'int': 2370} |
| `desktopPssKb` | {'int': 2370} |
| `hostPssKb` | {'int': 2370} |
| `kind` | {'str': 2370} |
| `memAvailableKb` | {'int': 2370} |
| `memTotalKb` | {'int': 2370} |
| `otherPssKb` | {'int': 2370} |
| `processes` | {'int': 2370} |
| `pssFallbackProcesses` | {'int': 2370} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2370} |
| `boundedLogPssKb` | {'int': 2370} |
| `boxNodeOtherPssKb` | {'int': 2370} |
| `cookiePersistPssKb` | {'int': 2370} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2370} |
| `execDaemonWindowProcesses` | {'int': 2370} |
| `execDaemonWindowPssKb` | {'int': 2370} |
| `kind` | {'str': 2370} |
| `playwrightServerPssKb` | {'int': 2370} |
| `playwrightWorkerPssKb` | {'int': 2370} |
| `sandHostPssKb` | {'int': 2370} |
| `sessionSyncPssKb` | {'int': 2370} |
| `supervisorPssKb` | {'int': 2370} |
| `uaGovernorPssKb` | {'int': 2370} |
| `unrecognizedNodeProcesses` | {'int': 2370} |
| `unrecognizedNodePssKb` | {'int': 2370} |
| `webBotAuthPssKb` | {'int': 2370} |
| `windowRouterPssKb` | {'int': 2370} |
| `xfcePanelPssKb` | {'int': 2370} |
| `xvfbPssKb` | {'int': 2370} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 585} |
| `kind` | {'str': 585} |
| `source` | {'str': 585} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2370 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
