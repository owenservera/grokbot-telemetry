# sandbox_telemetry_parse — 2026-12-16 23:58:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4154746 lines=9044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4051 |
| `process_role_sample` | 4051 |
| `store_fuse_start` | 932 |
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
| `chromeBrowserPssKb` | {'int': 4051} |
| `chromeGpuPssKb` | {'int': 4051} |
| `chromeOtherPssKb` | {'int': 4051} |
| `chromeProcesses` | {'int': 4051} |
| `chromeProfiles` | {'int': 4051} |
| `chromeRendererMaxPssKb` | {'int': 4051} |
| `chromeRendererPssKb` | {'int': 4051} |
| `chromeRenderers` | {'int': 4051} |
| `chromeTabs` | {'int': 4051} |
| `chromeTabsProbedProfiles` | {'int': 4051} |
| `chromeUtilityPssKb` | {'int': 4051} |
| `desktopPssKb` | {'int': 4051} |
| `hostPssKb` | {'int': 4051} |
| `kind` | {'str': 4051} |
| `memAvailableKb` | {'int': 4051} |
| `memTotalKb` | {'int': 4051} |
| `otherPssKb` | {'int': 4051} |
| `processes` | {'int': 4051} |
| `pssFallbackProcesses` | {'int': 4051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4051} |
| `boundedLogPssKb` | {'int': 4051} |
| `boxNodeOtherPssKb` | {'int': 4051} |
| `cookiePersistPssKb` | {'int': 4051} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4051} |
| `execDaemonWindowProcesses` | {'int': 4051} |
| `execDaemonWindowPssKb` | {'int': 4051} |
| `kind` | {'str': 4051} |
| `playwrightServerPssKb` | {'int': 4051} |
| `playwrightWorkerPssKb` | {'int': 4051} |
| `sandHostPssKb` | {'int': 4051} |
| `sessionSyncPssKb` | {'int': 4051} |
| `supervisorPssKb` | {'int': 4051} |
| `uaGovernorPssKb` | {'int': 4051} |
| `unrecognizedNodeProcesses` | {'int': 4051} |
| `unrecognizedNodePssKb` | {'int': 4051} |
| `webBotAuthPssKb` | {'int': 4051} |
| `windowRouterPssKb` | {'int': 4051} |
| `xfcePanelPssKb` | {'int': 4051} |
| `xvfbPssKb` | {'int': 4051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 932} |
| `kind` | {'str': 932} |
| `source` | {'str': 932} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
