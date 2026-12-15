# sandbox_telemetry_parse — 2026-12-15 21:12:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2970441 lines=6506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2897 |
| `process_role_sample` | 2897 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2897} |
| `chromeGpuPssKb` | {'int': 2897} |
| `chromeOtherPssKb` | {'int': 2897} |
| `chromeProcesses` | {'int': 2897} |
| `chromeProfiles` | {'int': 2897} |
| `chromeRendererMaxPssKb` | {'int': 2897} |
| `chromeRendererPssKb` | {'int': 2897} |
| `chromeRenderers` | {'int': 2897} |
| `chromeTabs` | {'int': 2897} |
| `chromeTabsProbedProfiles` | {'int': 2897} |
| `chromeUtilityPssKb` | {'int': 2897} |
| `desktopPssKb` | {'int': 2897} |
| `hostPssKb` | {'int': 2897} |
| `kind` | {'str': 2897} |
| `memAvailableKb` | {'int': 2897} |
| `memTotalKb` | {'int': 2897} |
| `otherPssKb` | {'int': 2897} |
| `processes` | {'int': 2897} |
| `pssFallbackProcesses` | {'int': 2897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2897} |
| `boundedLogPssKb` | {'int': 2897} |
| `boxNodeOtherPssKb` | {'int': 2897} |
| `cookiePersistPssKb` | {'int': 2897} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2897} |
| `execDaemonWindowProcesses` | {'int': 2897} |
| `execDaemonWindowPssKb` | {'int': 2897} |
| `kind` | {'str': 2897} |
| `playwrightServerPssKb` | {'int': 2897} |
| `playwrightWorkerPssKb` | {'int': 2897} |
| `sandHostPssKb` | {'int': 2897} |
| `sessionSyncPssKb` | {'int': 2897} |
| `supervisorPssKb` | {'int': 2897} |
| `uaGovernorPssKb` | {'int': 2897} |
| `unrecognizedNodeProcesses` | {'int': 2897} |
| `unrecognizedNodePssKb` | {'int': 2897} |
| `webBotAuthPssKb` | {'int': 2897} |
| `windowRouterPssKb` | {'int': 2897} |
| `xfcePanelPssKb` | {'int': 2897} |
| `xvfbPssKb` | {'int': 2897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
