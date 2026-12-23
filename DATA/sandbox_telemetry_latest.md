# sandbox_telemetry_parse — 2026-12-23 04:39:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8214917 lines=17821
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8013 |
| `process_role_sample` | 8013 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8013} |
| `chromeGpuPssKb` | {'int': 8013} |
| `chromeOtherPssKb` | {'int': 8013} |
| `chromeProcesses` | {'int': 8013} |
| `chromeProfiles` | {'int': 8013} |
| `chromeRendererMaxPssKb` | {'int': 8013} |
| `chromeRendererPssKb` | {'int': 8013} |
| `chromeRenderers` | {'int': 8013} |
| `chromeTabs` | {'int': 8013} |
| `chromeTabsProbedProfiles` | {'int': 8013} |
| `chromeUtilityPssKb` | {'int': 8013} |
| `desktopPssKb` | {'int': 8013} |
| `hostPssKb` | {'int': 8013} |
| `kind` | {'str': 8013} |
| `memAvailableKb` | {'int': 8013} |
| `memTotalKb` | {'int': 8013} |
| `otherPssKb` | {'int': 8013} |
| `processes` | {'int': 8013} |
| `pssFallbackProcesses` | {'int': 8013} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8013} |
| `boundedLogPssKb` | {'int': 8013} |
| `boxNodeOtherPssKb` | {'int': 8013} |
| `cookiePersistPssKb` | {'int': 8013} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8013} |
| `execDaemonWindowProcesses` | {'int': 8013} |
| `execDaemonWindowPssKb` | {'int': 8013} |
| `kind` | {'str': 8013} |
| `playwrightServerPssKb` | {'int': 8013} |
| `playwrightWorkerPssKb` | {'int': 8013} |
| `sandHostPssKb` | {'int': 8013} |
| `sessionSyncPssKb` | {'int': 8013} |
| `supervisorPssKb` | {'int': 8013} |
| `uaGovernorPssKb` | {'int': 8013} |
| `unrecognizedNodeProcesses` | {'int': 8013} |
| `unrecognizedNodePssKb` | {'int': 8013} |
| `webBotAuthPssKb` | {'int': 8013} |
| `windowRouterPssKb` | {'int': 8013} |
| `xfcePanelPssKb` | {'int': 8013} |
| `xvfbPssKb` | {'int': 8013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8013 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
