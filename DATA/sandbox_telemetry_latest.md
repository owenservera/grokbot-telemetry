# sandbox_telemetry_parse — 2026-12-15 06:54:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2347673 lines=5156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2291 |
| `process_role_sample` | 2291 |
| `store_fuse_start` | 566 |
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
| `chromeBrowserPssKb` | {'int': 2291} |
| `chromeGpuPssKb` | {'int': 2291} |
| `chromeOtherPssKb` | {'int': 2291} |
| `chromeProcesses` | {'int': 2291} |
| `chromeProfiles` | {'int': 2291} |
| `chromeRendererMaxPssKb` | {'int': 2291} |
| `chromeRendererPssKb` | {'int': 2291} |
| `chromeRenderers` | {'int': 2291} |
| `chromeTabs` | {'int': 2291} |
| `chromeTabsProbedProfiles` | {'int': 2291} |
| `chromeUtilityPssKb` | {'int': 2291} |
| `desktopPssKb` | {'int': 2291} |
| `hostPssKb` | {'int': 2291} |
| `kind` | {'str': 2291} |
| `memAvailableKb` | {'int': 2291} |
| `memTotalKb` | {'int': 2291} |
| `otherPssKb` | {'int': 2291} |
| `processes` | {'int': 2291} |
| `pssFallbackProcesses` | {'int': 2291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2291} |
| `boundedLogPssKb` | {'int': 2291} |
| `boxNodeOtherPssKb` | {'int': 2291} |
| `cookiePersistPssKb` | {'int': 2291} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2291} |
| `execDaemonWindowProcesses` | {'int': 2291} |
| `execDaemonWindowPssKb` | {'int': 2291} |
| `kind` | {'str': 2291} |
| `playwrightServerPssKb` | {'int': 2291} |
| `playwrightWorkerPssKb` | {'int': 2291} |
| `sandHostPssKb` | {'int': 2291} |
| `sessionSyncPssKb` | {'int': 2291} |
| `supervisorPssKb` | {'int': 2291} |
| `uaGovernorPssKb` | {'int': 2291} |
| `unrecognizedNodeProcesses` | {'int': 2291} |
| `unrecognizedNodePssKb` | {'int': 2291} |
| `webBotAuthPssKb` | {'int': 2291} |
| `windowRouterPssKb` | {'int': 2291} |
| `xfcePanelPssKb` | {'int': 2291} |
| `xvfbPssKb` | {'int': 2291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 566} |
| `kind` | {'str': 566} |
| `source` | {'str': 566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
