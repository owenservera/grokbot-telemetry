# sandbox_telemetry_parse — 2026-12-19 04:05:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6449919 lines=13994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6292 |
| `process_role_sample` | 6292 |
| `store_fuse_start` | 1400 |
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
| `chromeBrowserPssKb` | {'int': 6292} |
| `chromeGpuPssKb` | {'int': 6292} |
| `chromeOtherPssKb` | {'int': 6292} |
| `chromeProcesses` | {'int': 6292} |
| `chromeProfiles` | {'int': 6292} |
| `chromeRendererMaxPssKb` | {'int': 6292} |
| `chromeRendererPssKb` | {'int': 6292} |
| `chromeRenderers` | {'int': 6292} |
| `chromeTabs` | {'int': 6292} |
| `chromeTabsProbedProfiles` | {'int': 6292} |
| `chromeUtilityPssKb` | {'int': 6292} |
| `desktopPssKb` | {'int': 6292} |
| `hostPssKb` | {'int': 6292} |
| `kind` | {'str': 6292} |
| `memAvailableKb` | {'int': 6292} |
| `memTotalKb` | {'int': 6292} |
| `otherPssKb` | {'int': 6292} |
| `processes` | {'int': 6292} |
| `pssFallbackProcesses` | {'int': 6292} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6292} |
| `boundedLogPssKb` | {'int': 6292} |
| `boxNodeOtherPssKb` | {'int': 6292} |
| `cookiePersistPssKb` | {'int': 6292} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6292} |
| `execDaemonWindowProcesses` | {'int': 6292} |
| `execDaemonWindowPssKb` | {'int': 6292} |
| `kind` | {'str': 6292} |
| `playwrightServerPssKb` | {'int': 6292} |
| `playwrightWorkerPssKb` | {'int': 6292} |
| `sandHostPssKb` | {'int': 6292} |
| `sessionSyncPssKb` | {'int': 6292} |
| `supervisorPssKb` | {'int': 6292} |
| `uaGovernorPssKb` | {'int': 6292} |
| `unrecognizedNodeProcesses` | {'int': 6292} |
| `unrecognizedNodePssKb` | {'int': 6292} |
| `webBotAuthPssKb` | {'int': 6292} |
| `windowRouterPssKb` | {'int': 6292} |
| `xfcePanelPssKb` | {'int': 6292} |
| `xvfbPssKb` | {'int': 6292} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1400} |
| `kind` | {'str': 1400} |
| `source` | {'str': 1400} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6292 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
