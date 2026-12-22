# sandbox_telemetry_parse — 2026-12-22 19:12:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7825043 lines=16975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7634 |
| `process_role_sample` | 7634 |
| `store_fuse_start` | 1695 |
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
| `chromeBrowserPssKb` | {'int': 7634} |
| `chromeGpuPssKb` | {'int': 7634} |
| `chromeOtherPssKb` | {'int': 7634} |
| `chromeProcesses` | {'int': 7634} |
| `chromeProfiles` | {'int': 7634} |
| `chromeRendererMaxPssKb` | {'int': 7634} |
| `chromeRendererPssKb` | {'int': 7634} |
| `chromeRenderers` | {'int': 7634} |
| `chromeTabs` | {'int': 7634} |
| `chromeTabsProbedProfiles` | {'int': 7634} |
| `chromeUtilityPssKb` | {'int': 7634} |
| `desktopPssKb` | {'int': 7634} |
| `hostPssKb` | {'int': 7634} |
| `kind` | {'str': 7634} |
| `memAvailableKb` | {'int': 7634} |
| `memTotalKb` | {'int': 7634} |
| `otherPssKb` | {'int': 7634} |
| `processes` | {'int': 7634} |
| `pssFallbackProcesses` | {'int': 7634} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7634} |
| `boundedLogPssKb` | {'int': 7634} |
| `boxNodeOtherPssKb` | {'int': 7634} |
| `cookiePersistPssKb` | {'int': 7634} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7634} |
| `execDaemonWindowProcesses` | {'int': 7634} |
| `execDaemonWindowPssKb` | {'int': 7634} |
| `kind` | {'str': 7634} |
| `playwrightServerPssKb` | {'int': 7634} |
| `playwrightWorkerPssKb` | {'int': 7634} |
| `sandHostPssKb` | {'int': 7634} |
| `sessionSyncPssKb` | {'int': 7634} |
| `supervisorPssKb` | {'int': 7634} |
| `uaGovernorPssKb` | {'int': 7634} |
| `unrecognizedNodeProcesses` | {'int': 7634} |
| `unrecognizedNodePssKb` | {'int': 7634} |
| `webBotAuthPssKb` | {'int': 7634} |
| `windowRouterPssKb` | {'int': 7634} |
| `xfcePanelPssKb` | {'int': 7634} |
| `xvfbPssKb` | {'int': 7634} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1695} |
| `kind` | {'str': 1695} |
| `source` | {'str': 1695} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7634 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
