# sandbox_telemetry_parse — 2026-12-21 16:09:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6694697 lines=14525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6531 |
| `process_role_sample` | 6531 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6531} |
| `chromeGpuPssKb` | {'int': 6531} |
| `chromeOtherPssKb` | {'int': 6531} |
| `chromeProcesses` | {'int': 6531} |
| `chromeProfiles` | {'int': 6531} |
| `chromeRendererMaxPssKb` | {'int': 6531} |
| `chromeRendererPssKb` | {'int': 6531} |
| `chromeRenderers` | {'int': 6531} |
| `chromeTabs` | {'int': 6531} |
| `chromeTabsProbedProfiles` | {'int': 6531} |
| `chromeUtilityPssKb` | {'int': 6531} |
| `desktopPssKb` | {'int': 6531} |
| `hostPssKb` | {'int': 6531} |
| `kind` | {'str': 6531} |
| `memAvailableKb` | {'int': 6531} |
| `memTotalKb` | {'int': 6531} |
| `otherPssKb` | {'int': 6531} |
| `processes` | {'int': 6531} |
| `pssFallbackProcesses` | {'int': 6531} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6531} |
| `boundedLogPssKb` | {'int': 6531} |
| `boxNodeOtherPssKb` | {'int': 6531} |
| `cookiePersistPssKb` | {'int': 6531} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6531} |
| `execDaemonWindowProcesses` | {'int': 6531} |
| `execDaemonWindowPssKb` | {'int': 6531} |
| `kind` | {'str': 6531} |
| `playwrightServerPssKb` | {'int': 6531} |
| `playwrightWorkerPssKb` | {'int': 6531} |
| `sandHostPssKb` | {'int': 6531} |
| `sessionSyncPssKb` | {'int': 6531} |
| `supervisorPssKb` | {'int': 6531} |
| `uaGovernorPssKb` | {'int': 6531} |
| `unrecognizedNodeProcesses` | {'int': 6531} |
| `unrecognizedNodePssKb` | {'int': 6531} |
| `webBotAuthPssKb` | {'int': 6531} |
| `windowRouterPssKb` | {'int': 6531} |
| `xfcePanelPssKb` | {'int': 6531} |
| `xvfbPssKb` | {'int': 6531} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6531 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
