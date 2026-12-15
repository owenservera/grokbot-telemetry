# sandbox_telemetry_parse — 2026-12-15 17:34:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2802490 lines=6150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2733 |
| `process_role_sample` | 2733 |
| `store_fuse_start` | 674 |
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
| `chromeBrowserPssKb` | {'int': 2733} |
| `chromeGpuPssKb` | {'int': 2733} |
| `chromeOtherPssKb` | {'int': 2733} |
| `chromeProcesses` | {'int': 2733} |
| `chromeProfiles` | {'int': 2733} |
| `chromeRendererMaxPssKb` | {'int': 2733} |
| `chromeRendererPssKb` | {'int': 2733} |
| `chromeRenderers` | {'int': 2733} |
| `chromeTabs` | {'int': 2733} |
| `chromeTabsProbedProfiles` | {'int': 2733} |
| `chromeUtilityPssKb` | {'int': 2733} |
| `desktopPssKb` | {'int': 2733} |
| `hostPssKb` | {'int': 2733} |
| `kind` | {'str': 2733} |
| `memAvailableKb` | {'int': 2733} |
| `memTotalKb` | {'int': 2733} |
| `otherPssKb` | {'int': 2733} |
| `processes` | {'int': 2733} |
| `pssFallbackProcesses` | {'int': 2733} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2733} |
| `boundedLogPssKb` | {'int': 2733} |
| `boxNodeOtherPssKb` | {'int': 2733} |
| `cookiePersistPssKb` | {'int': 2733} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2733} |
| `execDaemonWindowProcesses` | {'int': 2733} |
| `execDaemonWindowPssKb` | {'int': 2733} |
| `kind` | {'str': 2733} |
| `playwrightServerPssKb` | {'int': 2733} |
| `playwrightWorkerPssKb` | {'int': 2733} |
| `sandHostPssKb` | {'int': 2733} |
| `sessionSyncPssKb` | {'int': 2733} |
| `supervisorPssKb` | {'int': 2733} |
| `uaGovernorPssKb` | {'int': 2733} |
| `unrecognizedNodeProcesses` | {'int': 2733} |
| `unrecognizedNodePssKb` | {'int': 2733} |
| `webBotAuthPssKb` | {'int': 2733} |
| `windowRouterPssKb` | {'int': 2733} |
| `xfcePanelPssKb` | {'int': 2733} |
| `xvfbPssKb` | {'int': 2733} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 674} |
| `kind` | {'str': 674} |
| `source` | {'str': 674} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2733 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
