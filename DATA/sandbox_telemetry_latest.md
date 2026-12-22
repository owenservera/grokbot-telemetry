# sandbox_telemetry_parse — 2026-12-22 01:17:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7096730 lines=15388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6925 |
| `process_role_sample` | 6925 |
| `store_fuse_start` | 1526 |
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
| `chromeBrowserPssKb` | {'int': 6925} |
| `chromeGpuPssKb` | {'int': 6925} |
| `chromeOtherPssKb` | {'int': 6925} |
| `chromeProcesses` | {'int': 6925} |
| `chromeProfiles` | {'int': 6925} |
| `chromeRendererMaxPssKb` | {'int': 6925} |
| `chromeRendererPssKb` | {'int': 6925} |
| `chromeRenderers` | {'int': 6925} |
| `chromeTabs` | {'int': 6925} |
| `chromeTabsProbedProfiles` | {'int': 6925} |
| `chromeUtilityPssKb` | {'int': 6925} |
| `desktopPssKb` | {'int': 6925} |
| `hostPssKb` | {'int': 6925} |
| `kind` | {'str': 6925} |
| `memAvailableKb` | {'int': 6925} |
| `memTotalKb` | {'int': 6925} |
| `otherPssKb` | {'int': 6925} |
| `processes` | {'int': 6925} |
| `pssFallbackProcesses` | {'int': 6925} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6925} |
| `boundedLogPssKb` | {'int': 6925} |
| `boxNodeOtherPssKb` | {'int': 6925} |
| `cookiePersistPssKb` | {'int': 6925} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6925} |
| `execDaemonWindowProcesses` | {'int': 6925} |
| `execDaemonWindowPssKb` | {'int': 6925} |
| `kind` | {'str': 6925} |
| `playwrightServerPssKb` | {'int': 6925} |
| `playwrightWorkerPssKb` | {'int': 6925} |
| `sandHostPssKb` | {'int': 6925} |
| `sessionSyncPssKb` | {'int': 6925} |
| `supervisorPssKb` | {'int': 6925} |
| `uaGovernorPssKb` | {'int': 6925} |
| `unrecognizedNodeProcesses` | {'int': 6925} |
| `unrecognizedNodePssKb` | {'int': 6925} |
| `webBotAuthPssKb` | {'int': 6925} |
| `windowRouterPssKb` | {'int': 6925} |
| `xfcePanelPssKb` | {'int': 6925} |
| `xvfbPssKb` | {'int': 6925} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1526} |
| `kind` | {'str': 1526} |
| `source` | {'str': 1526} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6925 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
