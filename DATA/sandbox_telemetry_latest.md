# sandbox_telemetry_parse — 2026-12-15 12:05:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2569922 lines=5642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2507 |
| `process_role_sample` | 2507 |
| `store_fuse_start` | 620 |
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
| `chromeBrowserPssKb` | {'int': 2507} |
| `chromeGpuPssKb` | {'int': 2507} |
| `chromeOtherPssKb` | {'int': 2507} |
| `chromeProcesses` | {'int': 2507} |
| `chromeProfiles` | {'int': 2507} |
| `chromeRendererMaxPssKb` | {'int': 2507} |
| `chromeRendererPssKb` | {'int': 2507} |
| `chromeRenderers` | {'int': 2507} |
| `chromeTabs` | {'int': 2507} |
| `chromeTabsProbedProfiles` | {'int': 2507} |
| `chromeUtilityPssKb` | {'int': 2507} |
| `desktopPssKb` | {'int': 2507} |
| `hostPssKb` | {'int': 2507} |
| `kind` | {'str': 2507} |
| `memAvailableKb` | {'int': 2507} |
| `memTotalKb` | {'int': 2507} |
| `otherPssKb` | {'int': 2507} |
| `processes` | {'int': 2507} |
| `pssFallbackProcesses` | {'int': 2507} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2507} |
| `boundedLogPssKb` | {'int': 2507} |
| `boxNodeOtherPssKb` | {'int': 2507} |
| `cookiePersistPssKb` | {'int': 2507} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2507} |
| `execDaemonWindowProcesses` | {'int': 2507} |
| `execDaemonWindowPssKb` | {'int': 2507} |
| `kind` | {'str': 2507} |
| `playwrightServerPssKb` | {'int': 2507} |
| `playwrightWorkerPssKb` | {'int': 2507} |
| `sandHostPssKb` | {'int': 2507} |
| `sessionSyncPssKb` | {'int': 2507} |
| `supervisorPssKb` | {'int': 2507} |
| `uaGovernorPssKb` | {'int': 2507} |
| `unrecognizedNodeProcesses` | {'int': 2507} |
| `unrecognizedNodePssKb` | {'int': 2507} |
| `webBotAuthPssKb` | {'int': 2507} |
| `windowRouterPssKb` | {'int': 2507} |
| `xfcePanelPssKb` | {'int': 2507} |
| `xvfbPssKb` | {'int': 2507} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 620} |
| `kind` | {'str': 620} |
| `source` | {'str': 620} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2507 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
