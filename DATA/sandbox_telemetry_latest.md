# sandbox_telemetry_parse — 2026-12-15 02:33:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2163521 lines=4754
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2112 |
| `process_role_sample` | 2112 |
| `store_fuse_start` | 522 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2112} |
| `chromeGpuPssKb` | {'int': 2112} |
| `chromeOtherPssKb` | {'int': 2112} |
| `chromeProcesses` | {'int': 2112} |
| `chromeProfiles` | {'int': 2112} |
| `chromeRendererMaxPssKb` | {'int': 2112} |
| `chromeRendererPssKb` | {'int': 2112} |
| `chromeRenderers` | {'int': 2112} |
| `chromeTabs` | {'int': 2112} |
| `chromeTabsProbedProfiles` | {'int': 2112} |
| `chromeUtilityPssKb` | {'int': 2112} |
| `desktopPssKb` | {'int': 2112} |
| `hostPssKb` | {'int': 2112} |
| `kind` | {'str': 2112} |
| `memAvailableKb` | {'int': 2112} |
| `memTotalKb` | {'int': 2112} |
| `otherPssKb` | {'int': 2112} |
| `processes` | {'int': 2112} |
| `pssFallbackProcesses` | {'int': 2112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2112} |
| `boundedLogPssKb` | {'int': 2112} |
| `boxNodeOtherPssKb` | {'int': 2112} |
| `cookiePersistPssKb` | {'int': 2112} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2112} |
| `execDaemonWindowProcesses` | {'int': 2112} |
| `execDaemonWindowPssKb` | {'int': 2112} |
| `kind` | {'str': 2112} |
| `playwrightServerPssKb` | {'int': 2112} |
| `playwrightWorkerPssKb` | {'int': 2112} |
| `sandHostPssKb` | {'int': 2112} |
| `sessionSyncPssKb` | {'int': 2112} |
| `supervisorPssKb` | {'int': 2112} |
| `uaGovernorPssKb` | {'int': 2112} |
| `unrecognizedNodeProcesses` | {'int': 2112} |
| `unrecognizedNodePssKb` | {'int': 2112} |
| `webBotAuthPssKb` | {'int': 2112} |
| `windowRouterPssKb` | {'int': 2112} |
| `xfcePanelPssKb` | {'int': 2112} |
| `xvfbPssKb` | {'int': 2112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 522} |
| `kind` | {'str': 522} |
| `source` | {'str': 522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
