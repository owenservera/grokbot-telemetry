# sandbox_telemetry_parse — 2026-12-16 14:45:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3728659 lines=8140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3635 |
| `process_role_sample` | 3635 |
| `store_fuse_start` | 860 |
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
| `chromeBrowserPssKb` | {'int': 3635} |
| `chromeGpuPssKb` | {'int': 3635} |
| `chromeOtherPssKb` | {'int': 3635} |
| `chromeProcesses` | {'int': 3635} |
| `chromeProfiles` | {'int': 3635} |
| `chromeRendererMaxPssKb` | {'int': 3635} |
| `chromeRendererPssKb` | {'int': 3635} |
| `chromeRenderers` | {'int': 3635} |
| `chromeTabs` | {'int': 3635} |
| `chromeTabsProbedProfiles` | {'int': 3635} |
| `chromeUtilityPssKb` | {'int': 3635} |
| `desktopPssKb` | {'int': 3635} |
| `hostPssKb` | {'int': 3635} |
| `kind` | {'str': 3635} |
| `memAvailableKb` | {'int': 3635} |
| `memTotalKb` | {'int': 3635} |
| `otherPssKb` | {'int': 3635} |
| `processes` | {'int': 3635} |
| `pssFallbackProcesses` | {'int': 3635} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3635} |
| `boundedLogPssKb` | {'int': 3635} |
| `boxNodeOtherPssKb` | {'int': 3635} |
| `cookiePersistPssKb` | {'int': 3635} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3635} |
| `execDaemonWindowProcesses` | {'int': 3635} |
| `execDaemonWindowPssKb` | {'int': 3635} |
| `kind` | {'str': 3635} |
| `playwrightServerPssKb` | {'int': 3635} |
| `playwrightWorkerPssKb` | {'int': 3635} |
| `sandHostPssKb` | {'int': 3635} |
| `sessionSyncPssKb` | {'int': 3635} |
| `supervisorPssKb` | {'int': 3635} |
| `uaGovernorPssKb` | {'int': 3635} |
| `unrecognizedNodeProcesses` | {'int': 3635} |
| `unrecognizedNodePssKb` | {'int': 3635} |
| `webBotAuthPssKb` | {'int': 3635} |
| `windowRouterPssKb` | {'int': 3635} |
| `xfcePanelPssKb` | {'int': 3635} |
| `xvfbPssKb` | {'int': 3635} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 860} |
| `kind` | {'str': 860} |
| `source` | {'str': 860} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3635 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
