# sandbox_telemetry_parse — 2026-12-16 22:40:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4095349 lines=8918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3993 |
| `process_role_sample` | 3993 |
| `store_fuse_start` | 922 |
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
| `chromeBrowserPssKb` | {'int': 3993} |
| `chromeGpuPssKb` | {'int': 3993} |
| `chromeOtherPssKb` | {'int': 3993} |
| `chromeProcesses` | {'int': 3993} |
| `chromeProfiles` | {'int': 3993} |
| `chromeRendererMaxPssKb` | {'int': 3993} |
| `chromeRendererPssKb` | {'int': 3993} |
| `chromeRenderers` | {'int': 3993} |
| `chromeTabs` | {'int': 3993} |
| `chromeTabsProbedProfiles` | {'int': 3993} |
| `chromeUtilityPssKb` | {'int': 3993} |
| `desktopPssKb` | {'int': 3993} |
| `hostPssKb` | {'int': 3993} |
| `kind` | {'str': 3993} |
| `memAvailableKb` | {'int': 3993} |
| `memTotalKb` | {'int': 3993} |
| `otherPssKb` | {'int': 3993} |
| `processes` | {'int': 3993} |
| `pssFallbackProcesses` | {'int': 3993} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3993} |
| `boundedLogPssKb` | {'int': 3993} |
| `boxNodeOtherPssKb` | {'int': 3993} |
| `cookiePersistPssKb` | {'int': 3993} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3993} |
| `execDaemonWindowProcesses` | {'int': 3993} |
| `execDaemonWindowPssKb` | {'int': 3993} |
| `kind` | {'str': 3993} |
| `playwrightServerPssKb` | {'int': 3993} |
| `playwrightWorkerPssKb` | {'int': 3993} |
| `sandHostPssKb` | {'int': 3993} |
| `sessionSyncPssKb` | {'int': 3993} |
| `supervisorPssKb` | {'int': 3993} |
| `uaGovernorPssKb` | {'int': 3993} |
| `unrecognizedNodeProcesses` | {'int': 3993} |
| `unrecognizedNodePssKb` | {'int': 3993} |
| `webBotAuthPssKb` | {'int': 3993} |
| `windowRouterPssKb` | {'int': 3993} |
| `xfcePanelPssKb` | {'int': 3993} |
| `xvfbPssKb` | {'int': 3993} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 922} |
| `kind` | {'str': 922} |
| `source` | {'str': 922} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3993 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
