# sandbox_telemetry_parse — 2026-12-16 17:34:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3864360 lines=8422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3768 |
| `process_role_sample` | 3768 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3768} |
| `chromeGpuPssKb` | {'int': 3768} |
| `chromeOtherPssKb` | {'int': 3768} |
| `chromeProcesses` | {'int': 3768} |
| `chromeProfiles` | {'int': 3768} |
| `chromeRendererMaxPssKb` | {'int': 3768} |
| `chromeRendererPssKb` | {'int': 3768} |
| `chromeRenderers` | {'int': 3768} |
| `chromeTabs` | {'int': 3768} |
| `chromeTabsProbedProfiles` | {'int': 3768} |
| `chromeUtilityPssKb` | {'int': 3768} |
| `desktopPssKb` | {'int': 3768} |
| `hostPssKb` | {'int': 3768} |
| `kind` | {'str': 3768} |
| `memAvailableKb` | {'int': 3768} |
| `memTotalKb` | {'int': 3768} |
| `otherPssKb` | {'int': 3768} |
| `processes` | {'int': 3768} |
| `pssFallbackProcesses` | {'int': 3768} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3768} |
| `boundedLogPssKb` | {'int': 3768} |
| `boxNodeOtherPssKb` | {'int': 3768} |
| `cookiePersistPssKb` | {'int': 3768} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3768} |
| `execDaemonWindowProcesses` | {'int': 3768} |
| `execDaemonWindowPssKb` | {'int': 3768} |
| `kind` | {'str': 3768} |
| `playwrightServerPssKb` | {'int': 3768} |
| `playwrightWorkerPssKb` | {'int': 3768} |
| `sandHostPssKb` | {'int': 3768} |
| `sessionSyncPssKb` | {'int': 3768} |
| `supervisorPssKb` | {'int': 3768} |
| `uaGovernorPssKb` | {'int': 3768} |
| `unrecognizedNodeProcesses` | {'int': 3768} |
| `unrecognizedNodePssKb` | {'int': 3768} |
| `webBotAuthPssKb` | {'int': 3768} |
| `windowRouterPssKb` | {'int': 3768} |
| `xfcePanelPssKb` | {'int': 3768} |
| `xvfbPssKb` | {'int': 3768} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3768 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
