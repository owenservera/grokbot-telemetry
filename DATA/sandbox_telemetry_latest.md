# sandbox_telemetry_parse — 2026-12-19 06:03:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6530787 lines=14171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6371 |
| `process_role_sample` | 6371 |
| `store_fuse_start` | 1419 |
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
| `chromeBrowserPssKb` | {'int': 6371} |
| `chromeGpuPssKb` | {'int': 6371} |
| `chromeOtherPssKb` | {'int': 6371} |
| `chromeProcesses` | {'int': 6371} |
| `chromeProfiles` | {'int': 6371} |
| `chromeRendererMaxPssKb` | {'int': 6371} |
| `chromeRendererPssKb` | {'int': 6371} |
| `chromeRenderers` | {'int': 6371} |
| `chromeTabs` | {'int': 6371} |
| `chromeTabsProbedProfiles` | {'int': 6371} |
| `chromeUtilityPssKb` | {'int': 6371} |
| `desktopPssKb` | {'int': 6371} |
| `hostPssKb` | {'int': 6371} |
| `kind` | {'str': 6371} |
| `memAvailableKb` | {'int': 6371} |
| `memTotalKb` | {'int': 6371} |
| `otherPssKb` | {'int': 6371} |
| `processes` | {'int': 6371} |
| `pssFallbackProcesses` | {'int': 6371} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6371} |
| `boundedLogPssKb` | {'int': 6371} |
| `boxNodeOtherPssKb` | {'int': 6371} |
| `cookiePersistPssKb` | {'int': 6371} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6371} |
| `execDaemonWindowProcesses` | {'int': 6371} |
| `execDaemonWindowPssKb` | {'int': 6371} |
| `kind` | {'str': 6371} |
| `playwrightServerPssKb` | {'int': 6371} |
| `playwrightWorkerPssKb` | {'int': 6371} |
| `sandHostPssKb` | {'int': 6371} |
| `sessionSyncPssKb` | {'int': 6371} |
| `supervisorPssKb` | {'int': 6371} |
| `uaGovernorPssKb` | {'int': 6371} |
| `unrecognizedNodeProcesses` | {'int': 6371} |
| `unrecognizedNodePssKb` | {'int': 6371} |
| `webBotAuthPssKb` | {'int': 6371} |
| `windowRouterPssKb` | {'int': 6371} |
| `xfcePanelPssKb` | {'int': 6371} |
| `xvfbPssKb` | {'int': 6371} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1419} |
| `kind` | {'str': 1419} |
| `source` | {'str': 1419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6371 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
