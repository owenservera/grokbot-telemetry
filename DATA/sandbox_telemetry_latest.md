# sandbox_telemetry_parse — 2026-12-17 20:30:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5099946 lines=11073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4972 |
| `process_role_sample` | 4972 |
| `store_fuse_start` | 1119 |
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
| `chromeBrowserPssKb` | {'int': 4972} |
| `chromeGpuPssKb` | {'int': 4972} |
| `chromeOtherPssKb` | {'int': 4972} |
| `chromeProcesses` | {'int': 4972} |
| `chromeProfiles` | {'int': 4972} |
| `chromeRendererMaxPssKb` | {'int': 4972} |
| `chromeRendererPssKb` | {'int': 4972} |
| `chromeRenderers` | {'int': 4972} |
| `chromeTabs` | {'int': 4972} |
| `chromeTabsProbedProfiles` | {'int': 4972} |
| `chromeUtilityPssKb` | {'int': 4972} |
| `desktopPssKb` | {'int': 4972} |
| `hostPssKb` | {'int': 4972} |
| `kind` | {'str': 4972} |
| `memAvailableKb` | {'int': 4972} |
| `memTotalKb` | {'int': 4972} |
| `otherPssKb` | {'int': 4972} |
| `processes` | {'int': 4972} |
| `pssFallbackProcesses` | {'int': 4972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4972} |
| `boundedLogPssKb` | {'int': 4972} |
| `boxNodeOtherPssKb` | {'int': 4972} |
| `cookiePersistPssKb` | {'int': 4972} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4972} |
| `execDaemonWindowProcesses` | {'int': 4972} |
| `execDaemonWindowPssKb` | {'int': 4972} |
| `kind` | {'str': 4972} |
| `playwrightServerPssKb` | {'int': 4972} |
| `playwrightWorkerPssKb` | {'int': 4972} |
| `sandHostPssKb` | {'int': 4972} |
| `sessionSyncPssKb` | {'int': 4972} |
| `supervisorPssKb` | {'int': 4972} |
| `uaGovernorPssKb` | {'int': 4972} |
| `unrecognizedNodeProcesses` | {'int': 4972} |
| `unrecognizedNodePssKb` | {'int': 4972} |
| `webBotAuthPssKb` | {'int': 4972} |
| `windowRouterPssKb` | {'int': 4972} |
| `xfcePanelPssKb` | {'int': 4972} |
| `xvfbPssKb` | {'int': 4972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1119} |
| `kind` | {'str': 1119} |
| `source` | {'str': 1119} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
