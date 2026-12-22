# sandbox_telemetry_parse — 2026-12-22 17:18:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7748935 lines=16810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7560 |
| `process_role_sample` | 7560 |
| `store_fuse_start` | 1678 |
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
| `chromeBrowserPssKb` | {'int': 7560} |
| `chromeGpuPssKb` | {'int': 7560} |
| `chromeOtherPssKb` | {'int': 7560} |
| `chromeProcesses` | {'int': 7560} |
| `chromeProfiles` | {'int': 7560} |
| `chromeRendererMaxPssKb` | {'int': 7560} |
| `chromeRendererPssKb` | {'int': 7560} |
| `chromeRenderers` | {'int': 7560} |
| `chromeTabs` | {'int': 7560} |
| `chromeTabsProbedProfiles` | {'int': 7560} |
| `chromeUtilityPssKb` | {'int': 7560} |
| `desktopPssKb` | {'int': 7560} |
| `hostPssKb` | {'int': 7560} |
| `kind` | {'str': 7560} |
| `memAvailableKb` | {'int': 7560} |
| `memTotalKb` | {'int': 7560} |
| `otherPssKb` | {'int': 7560} |
| `processes` | {'int': 7560} |
| `pssFallbackProcesses` | {'int': 7560} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7560} |
| `boundedLogPssKb` | {'int': 7560} |
| `boxNodeOtherPssKb` | {'int': 7560} |
| `cookiePersistPssKb` | {'int': 7560} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7560} |
| `execDaemonWindowProcesses` | {'int': 7560} |
| `execDaemonWindowPssKb` | {'int': 7560} |
| `kind` | {'str': 7560} |
| `playwrightServerPssKb` | {'int': 7560} |
| `playwrightWorkerPssKb` | {'int': 7560} |
| `sandHostPssKb` | {'int': 7560} |
| `sessionSyncPssKb` | {'int': 7560} |
| `supervisorPssKb` | {'int': 7560} |
| `uaGovernorPssKb` | {'int': 7560} |
| `unrecognizedNodeProcesses` | {'int': 7560} |
| `unrecognizedNodePssKb` | {'int': 7560} |
| `webBotAuthPssKb` | {'int': 7560} |
| `windowRouterPssKb` | {'int': 7560} |
| `xfcePanelPssKb` | {'int': 7560} |
| `xvfbPssKb` | {'int': 7560} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1678} |
| `kind` | {'str': 1678} |
| `source` | {'str': 1678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7560 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
