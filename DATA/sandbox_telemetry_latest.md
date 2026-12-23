# sandbox_telemetry_parse — 2026-12-23 07:44:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8363925 lines=18131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8159 |
| `process_role_sample` | 8159 |
| `store_fuse_start` | 1801 |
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
| `chromeBrowserPssKb` | {'int': 8159} |
| `chromeGpuPssKb` | {'int': 8159} |
| `chromeOtherPssKb` | {'int': 8159} |
| `chromeProcesses` | {'int': 8159} |
| `chromeProfiles` | {'int': 8159} |
| `chromeRendererMaxPssKb` | {'int': 8159} |
| `chromeRendererPssKb` | {'int': 8159} |
| `chromeRenderers` | {'int': 8159} |
| `chromeTabs` | {'int': 8159} |
| `chromeTabsProbedProfiles` | {'int': 8159} |
| `chromeUtilityPssKb` | {'int': 8159} |
| `desktopPssKb` | {'int': 8159} |
| `hostPssKb` | {'int': 8159} |
| `kind` | {'str': 8159} |
| `memAvailableKb` | {'int': 8159} |
| `memTotalKb` | {'int': 8159} |
| `otherPssKb` | {'int': 8159} |
| `processes` | {'int': 8159} |
| `pssFallbackProcesses` | {'int': 8159} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8159} |
| `boundedLogPssKb` | {'int': 8159} |
| `boxNodeOtherPssKb` | {'int': 8159} |
| `cookiePersistPssKb` | {'int': 8159} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8159} |
| `execDaemonWindowProcesses` | {'int': 8159} |
| `execDaemonWindowPssKb` | {'int': 8159} |
| `kind` | {'str': 8159} |
| `playwrightServerPssKb` | {'int': 8159} |
| `playwrightWorkerPssKb` | {'int': 8159} |
| `sandHostPssKb` | {'int': 8159} |
| `sessionSyncPssKb` | {'int': 8159} |
| `supervisorPssKb` | {'int': 8159} |
| `uaGovernorPssKb` | {'int': 8159} |
| `unrecognizedNodeProcesses` | {'int': 8159} |
| `unrecognizedNodePssKb` | {'int': 8159} |
| `webBotAuthPssKb` | {'int': 8159} |
| `windowRouterPssKb` | {'int': 8159} |
| `xfcePanelPssKb` | {'int': 8159} |
| `xvfbPssKb` | {'int': 8159} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1801} |
| `kind` | {'str': 1801} |
| `source` | {'str': 1801} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8159 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
