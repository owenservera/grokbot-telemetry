# sandbox_telemetry_parse — 2026-12-16 21:43:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4050101 lines=8820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3949 |
| `process_role_sample` | 3949 |
| `store_fuse_start` | 912 |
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
| `chromeBrowserPssKb` | {'int': 3949} |
| `chromeGpuPssKb` | {'int': 3949} |
| `chromeOtherPssKb` | {'int': 3949} |
| `chromeProcesses` | {'int': 3949} |
| `chromeProfiles` | {'int': 3949} |
| `chromeRendererMaxPssKb` | {'int': 3949} |
| `chromeRendererPssKb` | {'int': 3949} |
| `chromeRenderers` | {'int': 3949} |
| `chromeTabs` | {'int': 3949} |
| `chromeTabsProbedProfiles` | {'int': 3949} |
| `chromeUtilityPssKb` | {'int': 3949} |
| `desktopPssKb` | {'int': 3949} |
| `hostPssKb` | {'int': 3949} |
| `kind` | {'str': 3949} |
| `memAvailableKb` | {'int': 3949} |
| `memTotalKb` | {'int': 3949} |
| `otherPssKb` | {'int': 3949} |
| `processes` | {'int': 3949} |
| `pssFallbackProcesses` | {'int': 3949} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3949} |
| `boundedLogPssKb` | {'int': 3949} |
| `boxNodeOtherPssKb` | {'int': 3949} |
| `cookiePersistPssKb` | {'int': 3949} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3949} |
| `execDaemonWindowProcesses` | {'int': 3949} |
| `execDaemonWindowPssKb` | {'int': 3949} |
| `kind` | {'str': 3949} |
| `playwrightServerPssKb` | {'int': 3949} |
| `playwrightWorkerPssKb` | {'int': 3949} |
| `sandHostPssKb` | {'int': 3949} |
| `sessionSyncPssKb` | {'int': 3949} |
| `supervisorPssKb` | {'int': 3949} |
| `uaGovernorPssKb` | {'int': 3949} |
| `unrecognizedNodeProcesses` | {'int': 3949} |
| `unrecognizedNodePssKb` | {'int': 3949} |
| `webBotAuthPssKb` | {'int': 3949} |
| `windowRouterPssKb` | {'int': 3949} |
| `xfcePanelPssKb` | {'int': 3949} |
| `xvfbPssKb` | {'int': 3949} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 912} |
| `kind` | {'str': 912} |
| `source` | {'str': 912} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3949 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
