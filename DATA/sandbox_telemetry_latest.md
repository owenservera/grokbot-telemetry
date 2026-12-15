# sandbox_telemetry_parse — 2026-12-15 20:27:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2928830 lines=6422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2856 |
| `process_role_sample` | 2856 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 2856} |
| `chromeGpuPssKb` | {'int': 2856} |
| `chromeOtherPssKb` | {'int': 2856} |
| `chromeProcesses` | {'int': 2856} |
| `chromeProfiles` | {'int': 2856} |
| `chromeRendererMaxPssKb` | {'int': 2856} |
| `chromeRendererPssKb` | {'int': 2856} |
| `chromeRenderers` | {'int': 2856} |
| `chromeTabs` | {'int': 2856} |
| `chromeTabsProbedProfiles` | {'int': 2856} |
| `chromeUtilityPssKb` | {'int': 2856} |
| `desktopPssKb` | {'int': 2856} |
| `hostPssKb` | {'int': 2856} |
| `kind` | {'str': 2856} |
| `memAvailableKb` | {'int': 2856} |
| `memTotalKb` | {'int': 2856} |
| `otherPssKb` | {'int': 2856} |
| `processes` | {'int': 2856} |
| `pssFallbackProcesses` | {'int': 2856} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2856} |
| `boundedLogPssKb` | {'int': 2856} |
| `boxNodeOtherPssKb` | {'int': 2856} |
| `cookiePersistPssKb` | {'int': 2856} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2856} |
| `execDaemonWindowProcesses` | {'int': 2856} |
| `execDaemonWindowPssKb` | {'int': 2856} |
| `kind` | {'str': 2856} |
| `playwrightServerPssKb` | {'int': 2856} |
| `playwrightWorkerPssKb` | {'int': 2856} |
| `sandHostPssKb` | {'int': 2856} |
| `sessionSyncPssKb` | {'int': 2856} |
| `supervisorPssKb` | {'int': 2856} |
| `uaGovernorPssKb` | {'int': 2856} |
| `unrecognizedNodeProcesses` | {'int': 2856} |
| `unrecognizedNodePssKb` | {'int': 2856} |
| `webBotAuthPssKb` | {'int': 2856} |
| `windowRouterPssKb` | {'int': 2856} |
| `xfcePanelPssKb` | {'int': 2856} |
| `xvfbPssKb` | {'int': 2856} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2856 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
