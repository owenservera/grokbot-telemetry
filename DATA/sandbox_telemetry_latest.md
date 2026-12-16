# sandbox_telemetry_parse — 2026-12-16 17:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3865372 lines=8424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3769 |
| `process_role_sample` | 3769 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3769} |
| `chromeGpuPssKb` | {'int': 3769} |
| `chromeOtherPssKb` | {'int': 3769} |
| `chromeProcesses` | {'int': 3769} |
| `chromeProfiles` | {'int': 3769} |
| `chromeRendererMaxPssKb` | {'int': 3769} |
| `chromeRendererPssKb` | {'int': 3769} |
| `chromeRenderers` | {'int': 3769} |
| `chromeTabs` | {'int': 3769} |
| `chromeTabsProbedProfiles` | {'int': 3769} |
| `chromeUtilityPssKb` | {'int': 3769} |
| `desktopPssKb` | {'int': 3769} |
| `hostPssKb` | {'int': 3769} |
| `kind` | {'str': 3769} |
| `memAvailableKb` | {'int': 3769} |
| `memTotalKb` | {'int': 3769} |
| `otherPssKb` | {'int': 3769} |
| `processes` | {'int': 3769} |
| `pssFallbackProcesses` | {'int': 3769} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3769} |
| `boundedLogPssKb` | {'int': 3769} |
| `boxNodeOtherPssKb` | {'int': 3769} |
| `cookiePersistPssKb` | {'int': 3769} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3769} |
| `execDaemonWindowProcesses` | {'int': 3769} |
| `execDaemonWindowPssKb` | {'int': 3769} |
| `kind` | {'str': 3769} |
| `playwrightServerPssKb` | {'int': 3769} |
| `playwrightWorkerPssKb` | {'int': 3769} |
| `sandHostPssKb` | {'int': 3769} |
| `sessionSyncPssKb` | {'int': 3769} |
| `supervisorPssKb` | {'int': 3769} |
| `uaGovernorPssKb` | {'int': 3769} |
| `unrecognizedNodeProcesses` | {'int': 3769} |
| `unrecognizedNodePssKb` | {'int': 3769} |
| `webBotAuthPssKb` | {'int': 3769} |
| `windowRouterPssKb` | {'int': 3769} |
| `xfcePanelPssKb` | {'int': 3769} |
| `xvfbPssKb` | {'int': 3769} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3769 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
