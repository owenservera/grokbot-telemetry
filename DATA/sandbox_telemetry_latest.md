# sandbox_telemetry_parse — 2026-12-18 23:45:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6259150 lines=13584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6105 |
| `process_role_sample` | 6105 |
| `store_fuse_start` | 1364 |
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
| `chromeBrowserPssKb` | {'int': 6105} |
| `chromeGpuPssKb` | {'int': 6105} |
| `chromeOtherPssKb` | {'int': 6105} |
| `chromeProcesses` | {'int': 6105} |
| `chromeProfiles` | {'int': 6105} |
| `chromeRendererMaxPssKb` | {'int': 6105} |
| `chromeRendererPssKb` | {'int': 6105} |
| `chromeRenderers` | {'int': 6105} |
| `chromeTabs` | {'int': 6105} |
| `chromeTabsProbedProfiles` | {'int': 6105} |
| `chromeUtilityPssKb` | {'int': 6105} |
| `desktopPssKb` | {'int': 6105} |
| `hostPssKb` | {'int': 6105} |
| `kind` | {'str': 6105} |
| `memAvailableKb` | {'int': 6105} |
| `memTotalKb` | {'int': 6105} |
| `otherPssKb` | {'int': 6105} |
| `processes` | {'int': 6105} |
| `pssFallbackProcesses` | {'int': 6105} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6105} |
| `boundedLogPssKb` | {'int': 6105} |
| `boxNodeOtherPssKb` | {'int': 6105} |
| `cookiePersistPssKb` | {'int': 6105} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6105} |
| `execDaemonWindowProcesses` | {'int': 6105} |
| `execDaemonWindowPssKb` | {'int': 6105} |
| `kind` | {'str': 6105} |
| `playwrightServerPssKb` | {'int': 6105} |
| `playwrightWorkerPssKb` | {'int': 6105} |
| `sandHostPssKb` | {'int': 6105} |
| `sessionSyncPssKb` | {'int': 6105} |
| `supervisorPssKb` | {'int': 6105} |
| `uaGovernorPssKb` | {'int': 6105} |
| `unrecognizedNodeProcesses` | {'int': 6105} |
| `unrecognizedNodePssKb` | {'int': 6105} |
| `webBotAuthPssKb` | {'int': 6105} |
| `windowRouterPssKb` | {'int': 6105} |
| `xfcePanelPssKb` | {'int': 6105} |
| `xvfbPssKb` | {'int': 6105} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1364} |
| `kind` | {'str': 1364} |
| `source` | {'str': 1364} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6105 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
