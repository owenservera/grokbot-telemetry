# sandbox_telemetry_parse — 2026-12-23 06:50:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8316006 lines=18032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8112 |
| `process_role_sample` | 8112 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8112} |
| `chromeGpuPssKb` | {'int': 8112} |
| `chromeOtherPssKb` | {'int': 8112} |
| `chromeProcesses` | {'int': 8112} |
| `chromeProfiles` | {'int': 8112} |
| `chromeRendererMaxPssKb` | {'int': 8112} |
| `chromeRendererPssKb` | {'int': 8112} |
| `chromeRenderers` | {'int': 8112} |
| `chromeTabs` | {'int': 8112} |
| `chromeTabsProbedProfiles` | {'int': 8112} |
| `chromeUtilityPssKb` | {'int': 8112} |
| `desktopPssKb` | {'int': 8112} |
| `hostPssKb` | {'int': 8112} |
| `kind` | {'str': 8112} |
| `memAvailableKb` | {'int': 8112} |
| `memTotalKb` | {'int': 8112} |
| `otherPssKb` | {'int': 8112} |
| `processes` | {'int': 8112} |
| `pssFallbackProcesses` | {'int': 8112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8112} |
| `boundedLogPssKb` | {'int': 8112} |
| `boxNodeOtherPssKb` | {'int': 8112} |
| `cookiePersistPssKb` | {'int': 8112} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8112} |
| `execDaemonWindowProcesses` | {'int': 8112} |
| `execDaemonWindowPssKb` | {'int': 8112} |
| `kind` | {'str': 8112} |
| `playwrightServerPssKb` | {'int': 8112} |
| `playwrightWorkerPssKb` | {'int': 8112} |
| `sandHostPssKb` | {'int': 8112} |
| `sessionSyncPssKb` | {'int': 8112} |
| `supervisorPssKb` | {'int': 8112} |
| `uaGovernorPssKb` | {'int': 8112} |
| `unrecognizedNodeProcesses` | {'int': 8112} |
| `unrecognizedNodePssKb` | {'int': 8112} |
| `webBotAuthPssKb` | {'int': 8112} |
| `windowRouterPssKb` | {'int': 8112} |
| `xfcePanelPssKb` | {'int': 8112} |
| `xvfbPssKb` | {'int': 8112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
