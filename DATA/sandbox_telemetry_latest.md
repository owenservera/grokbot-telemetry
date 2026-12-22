# sandbox_telemetry_parse — 2026-12-22 20:14:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7870232 lines=17072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7678 |
| `process_role_sample` | 7678 |
| `store_fuse_start` | 1704 |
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
| `chromeBrowserPssKb` | {'int': 7678} |
| `chromeGpuPssKb` | {'int': 7678} |
| `chromeOtherPssKb` | {'int': 7678} |
| `chromeProcesses` | {'int': 7678} |
| `chromeProfiles` | {'int': 7678} |
| `chromeRendererMaxPssKb` | {'int': 7678} |
| `chromeRendererPssKb` | {'int': 7678} |
| `chromeRenderers` | {'int': 7678} |
| `chromeTabs` | {'int': 7678} |
| `chromeTabsProbedProfiles` | {'int': 7678} |
| `chromeUtilityPssKb` | {'int': 7678} |
| `desktopPssKb` | {'int': 7678} |
| `hostPssKb` | {'int': 7678} |
| `kind` | {'str': 7678} |
| `memAvailableKb` | {'int': 7678} |
| `memTotalKb` | {'int': 7678} |
| `otherPssKb` | {'int': 7678} |
| `processes` | {'int': 7678} |
| `pssFallbackProcesses` | {'int': 7678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7678} |
| `boundedLogPssKb` | {'int': 7678} |
| `boxNodeOtherPssKb` | {'int': 7678} |
| `cookiePersistPssKb` | {'int': 7678} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7678} |
| `execDaemonWindowProcesses` | {'int': 7678} |
| `execDaemonWindowPssKb` | {'int': 7678} |
| `kind` | {'str': 7678} |
| `playwrightServerPssKb` | {'int': 7678} |
| `playwrightWorkerPssKb` | {'int': 7678} |
| `sandHostPssKb` | {'int': 7678} |
| `sessionSyncPssKb` | {'int': 7678} |
| `supervisorPssKb` | {'int': 7678} |
| `uaGovernorPssKb` | {'int': 7678} |
| `unrecognizedNodeProcesses` | {'int': 7678} |
| `unrecognizedNodePssKb` | {'int': 7678} |
| `webBotAuthPssKb` | {'int': 7678} |
| `windowRouterPssKb` | {'int': 7678} |
| `xfcePanelPssKb` | {'int': 7678} |
| `xvfbPssKb` | {'int': 7678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1704} |
| `kind` | {'str': 1704} |
| `source` | {'str': 1704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
