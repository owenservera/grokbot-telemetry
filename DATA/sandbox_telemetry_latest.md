# sandbox_telemetry_parse — 2026-12-22 03:32:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7195926 lines=15604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7022 |
| `process_role_sample` | 7022 |
| `store_fuse_start` | 1548 |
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
| `chromeBrowserPssKb` | {'int': 7022} |
| `chromeGpuPssKb` | {'int': 7022} |
| `chromeOtherPssKb` | {'int': 7022} |
| `chromeProcesses` | {'int': 7022} |
| `chromeProfiles` | {'int': 7022} |
| `chromeRendererMaxPssKb` | {'int': 7022} |
| `chromeRendererPssKb` | {'int': 7022} |
| `chromeRenderers` | {'int': 7022} |
| `chromeTabs` | {'int': 7022} |
| `chromeTabsProbedProfiles` | {'int': 7022} |
| `chromeUtilityPssKb` | {'int': 7022} |
| `desktopPssKb` | {'int': 7022} |
| `hostPssKb` | {'int': 7022} |
| `kind` | {'str': 7022} |
| `memAvailableKb` | {'int': 7022} |
| `memTotalKb` | {'int': 7022} |
| `otherPssKb` | {'int': 7022} |
| `processes` | {'int': 7022} |
| `pssFallbackProcesses` | {'int': 7022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7022} |
| `boundedLogPssKb` | {'int': 7022} |
| `boxNodeOtherPssKb` | {'int': 7022} |
| `cookiePersistPssKb` | {'int': 7022} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7022} |
| `execDaemonWindowProcesses` | {'int': 7022} |
| `execDaemonWindowPssKb` | {'int': 7022} |
| `kind` | {'str': 7022} |
| `playwrightServerPssKb` | {'int': 7022} |
| `playwrightWorkerPssKb` | {'int': 7022} |
| `sandHostPssKb` | {'int': 7022} |
| `sessionSyncPssKb` | {'int': 7022} |
| `supervisorPssKb` | {'int': 7022} |
| `uaGovernorPssKb` | {'int': 7022} |
| `unrecognizedNodeProcesses` | {'int': 7022} |
| `unrecognizedNodePssKb` | {'int': 7022} |
| `webBotAuthPssKb` | {'int': 7022} |
| `windowRouterPssKb` | {'int': 7022} |
| `xfcePanelPssKb` | {'int': 7022} |
| `xvfbPssKb` | {'int': 7022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1548} |
| `kind` | {'str': 1548} |
| `source` | {'str': 1548} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
