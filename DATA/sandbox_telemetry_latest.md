# sandbox_telemetry_parse — 2026-12-16 17:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3854241 lines=8402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3758 |
| `process_role_sample` | 3758 |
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
| `chromeBrowserPssKb` | {'int': 3758} |
| `chromeGpuPssKb` | {'int': 3758} |
| `chromeOtherPssKb` | {'int': 3758} |
| `chromeProcesses` | {'int': 3758} |
| `chromeProfiles` | {'int': 3758} |
| `chromeRendererMaxPssKb` | {'int': 3758} |
| `chromeRendererPssKb` | {'int': 3758} |
| `chromeRenderers` | {'int': 3758} |
| `chromeTabs` | {'int': 3758} |
| `chromeTabsProbedProfiles` | {'int': 3758} |
| `chromeUtilityPssKb` | {'int': 3758} |
| `desktopPssKb` | {'int': 3758} |
| `hostPssKb` | {'int': 3758} |
| `kind` | {'str': 3758} |
| `memAvailableKb` | {'int': 3758} |
| `memTotalKb` | {'int': 3758} |
| `otherPssKb` | {'int': 3758} |
| `processes` | {'int': 3758} |
| `pssFallbackProcesses` | {'int': 3758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3758} |
| `boundedLogPssKb` | {'int': 3758} |
| `boxNodeOtherPssKb` | {'int': 3758} |
| `cookiePersistPssKb` | {'int': 3758} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3758} |
| `execDaemonWindowProcesses` | {'int': 3758} |
| `execDaemonWindowPssKb` | {'int': 3758} |
| `kind` | {'str': 3758} |
| `playwrightServerPssKb` | {'int': 3758} |
| `playwrightWorkerPssKb` | {'int': 3758} |
| `sandHostPssKb` | {'int': 3758} |
| `sessionSyncPssKb` | {'int': 3758} |
| `supervisorPssKb` | {'int': 3758} |
| `uaGovernorPssKb` | {'int': 3758} |
| `unrecognizedNodeProcesses` | {'int': 3758} |
| `unrecognizedNodePssKb` | {'int': 3758} |
| `webBotAuthPssKb` | {'int': 3758} |
| `windowRouterPssKb` | {'int': 3758} |
| `xfcePanelPssKb` | {'int': 3758} |
| `xvfbPssKb` | {'int': 3758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
