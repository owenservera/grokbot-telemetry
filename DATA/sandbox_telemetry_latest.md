# sandbox_telemetry_parse — 2026-12-21 19:34:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6844783 lines=14847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6678 |
| `process_role_sample` | 6678 |
| `store_fuse_start` | 1479 |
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
| `chromeBrowserPssKb` | {'int': 6678} |
| `chromeGpuPssKb` | {'int': 6678} |
| `chromeOtherPssKb` | {'int': 6678} |
| `chromeProcesses` | {'int': 6678} |
| `chromeProfiles` | {'int': 6678} |
| `chromeRendererMaxPssKb` | {'int': 6678} |
| `chromeRendererPssKb` | {'int': 6678} |
| `chromeRenderers` | {'int': 6678} |
| `chromeTabs` | {'int': 6678} |
| `chromeTabsProbedProfiles` | {'int': 6678} |
| `chromeUtilityPssKb` | {'int': 6678} |
| `desktopPssKb` | {'int': 6678} |
| `hostPssKb` | {'int': 6678} |
| `kind` | {'str': 6678} |
| `memAvailableKb` | {'int': 6678} |
| `memTotalKb` | {'int': 6678} |
| `otherPssKb` | {'int': 6678} |
| `processes` | {'int': 6678} |
| `pssFallbackProcesses` | {'int': 6678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6678} |
| `boundedLogPssKb` | {'int': 6678} |
| `boxNodeOtherPssKb` | {'int': 6678} |
| `cookiePersistPssKb` | {'int': 6678} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6678} |
| `execDaemonWindowProcesses` | {'int': 6678} |
| `execDaemonWindowPssKb` | {'int': 6678} |
| `kind` | {'str': 6678} |
| `playwrightServerPssKb` | {'int': 6678} |
| `playwrightWorkerPssKb` | {'int': 6678} |
| `sandHostPssKb` | {'int': 6678} |
| `sessionSyncPssKb` | {'int': 6678} |
| `supervisorPssKb` | {'int': 6678} |
| `uaGovernorPssKb` | {'int': 6678} |
| `unrecognizedNodeProcesses` | {'int': 6678} |
| `unrecognizedNodePssKb` | {'int': 6678} |
| `webBotAuthPssKb` | {'int': 6678} |
| `windowRouterPssKb` | {'int': 6678} |
| `xfcePanelPssKb` | {'int': 6678} |
| `xvfbPssKb` | {'int': 6678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1479} |
| `kind` | {'str': 1479} |
| `source` | {'str': 1479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
