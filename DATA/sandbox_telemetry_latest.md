# sandbox_telemetry_parse — 2026-12-21 20:59:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6911844 lines=14988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6744 |
| `process_role_sample` | 6744 |
| `store_fuse_start` | 1488 |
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
| `chromeBrowserPssKb` | {'int': 6744} |
| `chromeGpuPssKb` | {'int': 6744} |
| `chromeOtherPssKb` | {'int': 6744} |
| `chromeProcesses` | {'int': 6744} |
| `chromeProfiles` | {'int': 6744} |
| `chromeRendererMaxPssKb` | {'int': 6744} |
| `chromeRendererPssKb` | {'int': 6744} |
| `chromeRenderers` | {'int': 6744} |
| `chromeTabs` | {'int': 6744} |
| `chromeTabsProbedProfiles` | {'int': 6744} |
| `chromeUtilityPssKb` | {'int': 6744} |
| `desktopPssKb` | {'int': 6744} |
| `hostPssKb` | {'int': 6744} |
| `kind` | {'str': 6744} |
| `memAvailableKb` | {'int': 6744} |
| `memTotalKb` | {'int': 6744} |
| `otherPssKb` | {'int': 6744} |
| `processes` | {'int': 6744} |
| `pssFallbackProcesses` | {'int': 6744} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6744} |
| `boundedLogPssKb` | {'int': 6744} |
| `boxNodeOtherPssKb` | {'int': 6744} |
| `cookiePersistPssKb` | {'int': 6744} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6744} |
| `execDaemonWindowProcesses` | {'int': 6744} |
| `execDaemonWindowPssKb` | {'int': 6744} |
| `kind` | {'str': 6744} |
| `playwrightServerPssKb` | {'int': 6744} |
| `playwrightWorkerPssKb` | {'int': 6744} |
| `sandHostPssKb` | {'int': 6744} |
| `sessionSyncPssKb` | {'int': 6744} |
| `supervisorPssKb` | {'int': 6744} |
| `uaGovernorPssKb` | {'int': 6744} |
| `unrecognizedNodeProcesses` | {'int': 6744} |
| `unrecognizedNodePssKb` | {'int': 6744} |
| `webBotAuthPssKb` | {'int': 6744} |
| `windowRouterPssKb` | {'int': 6744} |
| `xfcePanelPssKb` | {'int': 6744} |
| `xvfbPssKb` | {'int': 6744} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1488} |
| `kind` | {'str': 1488} |
| `source` | {'str': 1488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6744 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
