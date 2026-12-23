# sandbox_telemetry_parse — 2026-12-23 01:50:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8094078 lines=17565
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7895 |
| `process_role_sample` | 7895 |
| `store_fuse_start` | 1763 |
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
| `chromeBrowserPssKb` | {'int': 7895} |
| `chromeGpuPssKb` | {'int': 7895} |
| `chromeOtherPssKb` | {'int': 7895} |
| `chromeProcesses` | {'int': 7895} |
| `chromeProfiles` | {'int': 7895} |
| `chromeRendererMaxPssKb` | {'int': 7895} |
| `chromeRendererPssKb` | {'int': 7895} |
| `chromeRenderers` | {'int': 7895} |
| `chromeTabs` | {'int': 7895} |
| `chromeTabsProbedProfiles` | {'int': 7895} |
| `chromeUtilityPssKb` | {'int': 7895} |
| `desktopPssKb` | {'int': 7895} |
| `hostPssKb` | {'int': 7895} |
| `kind` | {'str': 7895} |
| `memAvailableKb` | {'int': 7895} |
| `memTotalKb` | {'int': 7895} |
| `otherPssKb` | {'int': 7895} |
| `processes` | {'int': 7895} |
| `pssFallbackProcesses` | {'int': 7895} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7895} |
| `boundedLogPssKb` | {'int': 7895} |
| `boxNodeOtherPssKb` | {'int': 7895} |
| `cookiePersistPssKb` | {'int': 7895} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7895} |
| `execDaemonWindowProcesses` | {'int': 7895} |
| `execDaemonWindowPssKb` | {'int': 7895} |
| `kind` | {'str': 7895} |
| `playwrightServerPssKb` | {'int': 7895} |
| `playwrightWorkerPssKb` | {'int': 7895} |
| `sandHostPssKb` | {'int': 7895} |
| `sessionSyncPssKb` | {'int': 7895} |
| `supervisorPssKb` | {'int': 7895} |
| `uaGovernorPssKb` | {'int': 7895} |
| `unrecognizedNodeProcesses` | {'int': 7895} |
| `unrecognizedNodePssKb` | {'int': 7895} |
| `webBotAuthPssKb` | {'int': 7895} |
| `windowRouterPssKb` | {'int': 7895} |
| `xfcePanelPssKb` | {'int': 7895} |
| `xvfbPssKb` | {'int': 7895} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1763} |
| `kind` | {'str': 1763} |
| `source` | {'str': 1763} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7895 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
