# sandbox_telemetry_parse — 2026-12-18 23:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6232482 lines=13525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6079 |
| `process_role_sample` | 6079 |
| `store_fuse_start` | 1357 |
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
| `chromeBrowserPssKb` | {'int': 6079} |
| `chromeGpuPssKb` | {'int': 6079} |
| `chromeOtherPssKb` | {'int': 6079} |
| `chromeProcesses` | {'int': 6079} |
| `chromeProfiles` | {'int': 6079} |
| `chromeRendererMaxPssKb` | {'int': 6079} |
| `chromeRendererPssKb` | {'int': 6079} |
| `chromeRenderers` | {'int': 6079} |
| `chromeTabs` | {'int': 6079} |
| `chromeTabsProbedProfiles` | {'int': 6079} |
| `chromeUtilityPssKb` | {'int': 6079} |
| `desktopPssKb` | {'int': 6079} |
| `hostPssKb` | {'int': 6079} |
| `kind` | {'str': 6079} |
| `memAvailableKb` | {'int': 6079} |
| `memTotalKb` | {'int': 6079} |
| `otherPssKb` | {'int': 6079} |
| `processes` | {'int': 6079} |
| `pssFallbackProcesses` | {'int': 6079} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6079} |
| `boundedLogPssKb` | {'int': 6079} |
| `boxNodeOtherPssKb` | {'int': 6079} |
| `cookiePersistPssKb` | {'int': 6079} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6079} |
| `execDaemonWindowProcesses` | {'int': 6079} |
| `execDaemonWindowPssKb` | {'int': 6079} |
| `kind` | {'str': 6079} |
| `playwrightServerPssKb` | {'int': 6079} |
| `playwrightWorkerPssKb` | {'int': 6079} |
| `sandHostPssKb` | {'int': 6079} |
| `sessionSyncPssKb` | {'int': 6079} |
| `supervisorPssKb` | {'int': 6079} |
| `uaGovernorPssKb` | {'int': 6079} |
| `unrecognizedNodeProcesses` | {'int': 6079} |
| `unrecognizedNodePssKb` | {'int': 6079} |
| `webBotAuthPssKb` | {'int': 6079} |
| `windowRouterPssKb` | {'int': 6079} |
| `xfcePanelPssKb` | {'int': 6079} |
| `xvfbPssKb` | {'int': 6079} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1357} |
| `kind` | {'str': 1357} |
| `source` | {'str': 1357} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6079 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
