# sandbox_telemetry_parse — 2026-12-21 18:02:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6782238 lines=14709
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6617 |
| `process_role_sample` | 6617 |
| `store_fuse_start` | 1463 |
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
| `chromeBrowserPssKb` | {'int': 6617} |
| `chromeGpuPssKb` | {'int': 6617} |
| `chromeOtherPssKb` | {'int': 6617} |
| `chromeProcesses` | {'int': 6617} |
| `chromeProfiles` | {'int': 6617} |
| `chromeRendererMaxPssKb` | {'int': 6617} |
| `chromeRendererPssKb` | {'int': 6617} |
| `chromeRenderers` | {'int': 6617} |
| `chromeTabs` | {'int': 6617} |
| `chromeTabsProbedProfiles` | {'int': 6617} |
| `chromeUtilityPssKb` | {'int': 6617} |
| `desktopPssKb` | {'int': 6617} |
| `hostPssKb` | {'int': 6617} |
| `kind` | {'str': 6617} |
| `memAvailableKb` | {'int': 6617} |
| `memTotalKb` | {'int': 6617} |
| `otherPssKb` | {'int': 6617} |
| `processes` | {'int': 6617} |
| `pssFallbackProcesses` | {'int': 6617} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6617} |
| `boundedLogPssKb` | {'int': 6617} |
| `boxNodeOtherPssKb` | {'int': 6617} |
| `cookiePersistPssKb` | {'int': 6617} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6617} |
| `execDaemonWindowProcesses` | {'int': 6617} |
| `execDaemonWindowPssKb` | {'int': 6617} |
| `kind` | {'str': 6617} |
| `playwrightServerPssKb` | {'int': 6617} |
| `playwrightWorkerPssKb` | {'int': 6617} |
| `sandHostPssKb` | {'int': 6617} |
| `sessionSyncPssKb` | {'int': 6617} |
| `supervisorPssKb` | {'int': 6617} |
| `uaGovernorPssKb` | {'int': 6617} |
| `unrecognizedNodeProcesses` | {'int': 6617} |
| `unrecognizedNodePssKb` | {'int': 6617} |
| `webBotAuthPssKb` | {'int': 6617} |
| `windowRouterPssKb` | {'int': 6617} |
| `xfcePanelPssKb` | {'int': 6617} |
| `xvfbPssKb` | {'int': 6617} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1463} |
| `kind` | {'str': 1463} |
| `source` | {'str': 1463} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6617 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
