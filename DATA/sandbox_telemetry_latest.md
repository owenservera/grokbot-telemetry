# sandbox_telemetry_parse — 2026-12-22 03:53:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7207140 lines=15628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7033 |
| `process_role_sample` | 7033 |
| `store_fuse_start` | 1550 |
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
| `chromeBrowserPssKb` | {'int': 7033} |
| `chromeGpuPssKb` | {'int': 7033} |
| `chromeOtherPssKb` | {'int': 7033} |
| `chromeProcesses` | {'int': 7033} |
| `chromeProfiles` | {'int': 7033} |
| `chromeRendererMaxPssKb` | {'int': 7033} |
| `chromeRendererPssKb` | {'int': 7033} |
| `chromeRenderers` | {'int': 7033} |
| `chromeTabs` | {'int': 7033} |
| `chromeTabsProbedProfiles` | {'int': 7033} |
| `chromeUtilityPssKb` | {'int': 7033} |
| `desktopPssKb` | {'int': 7033} |
| `hostPssKb` | {'int': 7033} |
| `kind` | {'str': 7033} |
| `memAvailableKb` | {'int': 7033} |
| `memTotalKb` | {'int': 7033} |
| `otherPssKb` | {'int': 7033} |
| `processes` | {'int': 7033} |
| `pssFallbackProcesses` | {'int': 7033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7033} |
| `boundedLogPssKb` | {'int': 7033} |
| `boxNodeOtherPssKb` | {'int': 7033} |
| `cookiePersistPssKb` | {'int': 7033} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7033} |
| `execDaemonWindowProcesses` | {'int': 7033} |
| `execDaemonWindowPssKb` | {'int': 7033} |
| `kind` | {'str': 7033} |
| `playwrightServerPssKb` | {'int': 7033} |
| `playwrightWorkerPssKb` | {'int': 7033} |
| `sandHostPssKb` | {'int': 7033} |
| `sessionSyncPssKb` | {'int': 7033} |
| `supervisorPssKb` | {'int': 7033} |
| `uaGovernorPssKb` | {'int': 7033} |
| `unrecognizedNodeProcesses` | {'int': 7033} |
| `unrecognizedNodePssKb` | {'int': 7033} |
| `webBotAuthPssKb` | {'int': 7033} |
| `windowRouterPssKb` | {'int': 7033} |
| `xfcePanelPssKb` | {'int': 7033} |
| `xvfbPssKb` | {'int': 7033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1550} |
| `kind` | {'str': 1550} |
| `source` | {'str': 1550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
