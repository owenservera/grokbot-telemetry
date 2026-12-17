# sandbox_telemetry_parse — 2026-12-17 21:24:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5137990 lines=11156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5009 |
| `process_role_sample` | 5009 |
| `store_fuse_start` | 1128 |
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
| `chromeBrowserPssKb` | {'int': 5009} |
| `chromeGpuPssKb` | {'int': 5009} |
| `chromeOtherPssKb` | {'int': 5009} |
| `chromeProcesses` | {'int': 5009} |
| `chromeProfiles` | {'int': 5009} |
| `chromeRendererMaxPssKb` | {'int': 5009} |
| `chromeRendererPssKb` | {'int': 5009} |
| `chromeRenderers` | {'int': 5009} |
| `chromeTabs` | {'int': 5009} |
| `chromeTabsProbedProfiles` | {'int': 5009} |
| `chromeUtilityPssKb` | {'int': 5009} |
| `desktopPssKb` | {'int': 5009} |
| `hostPssKb` | {'int': 5009} |
| `kind` | {'str': 5009} |
| `memAvailableKb` | {'int': 5009} |
| `memTotalKb` | {'int': 5009} |
| `otherPssKb` | {'int': 5009} |
| `processes` | {'int': 5009} |
| `pssFallbackProcesses` | {'int': 5009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5009} |
| `boundedLogPssKb` | {'int': 5009} |
| `boxNodeOtherPssKb` | {'int': 5009} |
| `cookiePersistPssKb` | {'int': 5009} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5009} |
| `execDaemonWindowProcesses` | {'int': 5009} |
| `execDaemonWindowPssKb` | {'int': 5009} |
| `kind` | {'str': 5009} |
| `playwrightServerPssKb` | {'int': 5009} |
| `playwrightWorkerPssKb` | {'int': 5009} |
| `sandHostPssKb` | {'int': 5009} |
| `sessionSyncPssKb` | {'int': 5009} |
| `supervisorPssKb` | {'int': 5009} |
| `uaGovernorPssKb` | {'int': 5009} |
| `unrecognizedNodeProcesses` | {'int': 5009} |
| `unrecognizedNodePssKb` | {'int': 5009} |
| `webBotAuthPssKb` | {'int': 5009} |
| `windowRouterPssKb` | {'int': 5009} |
| `xfcePanelPssKb` | {'int': 5009} |
| `xvfbPssKb` | {'int': 5009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1128} |
| `kind` | {'str': 1128} |
| `source` | {'str': 1128} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
