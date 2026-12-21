# sandbox_telemetry_parse — 2026-12-21 20:49:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6905735 lines=14975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6738 |
| `process_role_sample` | 6738 |
| `store_fuse_start` | 1487 |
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
| `chromeBrowserPssKb` | {'int': 6738} |
| `chromeGpuPssKb` | {'int': 6738} |
| `chromeOtherPssKb` | {'int': 6738} |
| `chromeProcesses` | {'int': 6738} |
| `chromeProfiles` | {'int': 6738} |
| `chromeRendererMaxPssKb` | {'int': 6738} |
| `chromeRendererPssKb` | {'int': 6738} |
| `chromeRenderers` | {'int': 6738} |
| `chromeTabs` | {'int': 6738} |
| `chromeTabsProbedProfiles` | {'int': 6738} |
| `chromeUtilityPssKb` | {'int': 6738} |
| `desktopPssKb` | {'int': 6738} |
| `hostPssKb` | {'int': 6738} |
| `kind` | {'str': 6738} |
| `memAvailableKb` | {'int': 6738} |
| `memTotalKb` | {'int': 6738} |
| `otherPssKb` | {'int': 6738} |
| `processes` | {'int': 6738} |
| `pssFallbackProcesses` | {'int': 6738} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6738} |
| `boundedLogPssKb` | {'int': 6738} |
| `boxNodeOtherPssKb` | {'int': 6738} |
| `cookiePersistPssKb` | {'int': 6738} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6738} |
| `execDaemonWindowProcesses` | {'int': 6738} |
| `execDaemonWindowPssKb` | {'int': 6738} |
| `kind` | {'str': 6738} |
| `playwrightServerPssKb` | {'int': 6738} |
| `playwrightWorkerPssKb` | {'int': 6738} |
| `sandHostPssKb` | {'int': 6738} |
| `sessionSyncPssKb` | {'int': 6738} |
| `supervisorPssKb` | {'int': 6738} |
| `uaGovernorPssKb` | {'int': 6738} |
| `unrecognizedNodeProcesses` | {'int': 6738} |
| `unrecognizedNodePssKb` | {'int': 6738} |
| `webBotAuthPssKb` | {'int': 6738} |
| `windowRouterPssKb` | {'int': 6738} |
| `xfcePanelPssKb` | {'int': 6738} |
| `xvfbPssKb` | {'int': 6738} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1487} |
| `kind` | {'str': 1487} |
| `source` | {'str': 1487} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6738 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
