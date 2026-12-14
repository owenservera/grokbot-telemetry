# sandbox_telemetry_parse — 2026-12-15 00:41:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2079486 lines=4574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2030 |
| `process_role_sample` | 2030 |
| `store_fuse_start` | 506 |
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
| `chromeBrowserPssKb` | {'int': 2030} |
| `chromeGpuPssKb` | {'int': 2030} |
| `chromeOtherPssKb` | {'int': 2030} |
| `chromeProcesses` | {'int': 2030} |
| `chromeProfiles` | {'int': 2030} |
| `chromeRendererMaxPssKb` | {'int': 2030} |
| `chromeRendererPssKb` | {'int': 2030} |
| `chromeRenderers` | {'int': 2030} |
| `chromeTabs` | {'int': 2030} |
| `chromeTabsProbedProfiles` | {'int': 2030} |
| `chromeUtilityPssKb` | {'int': 2030} |
| `desktopPssKb` | {'int': 2030} |
| `hostPssKb` | {'int': 2030} |
| `kind` | {'str': 2030} |
| `memAvailableKb` | {'int': 2030} |
| `memTotalKb` | {'int': 2030} |
| `otherPssKb` | {'int': 2030} |
| `processes` | {'int': 2030} |
| `pssFallbackProcesses` | {'int': 2030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2030} |
| `boundedLogPssKb` | {'int': 2030} |
| `boxNodeOtherPssKb` | {'int': 2030} |
| `cookiePersistPssKb` | {'int': 2030} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2030} |
| `execDaemonWindowProcesses` | {'int': 2030} |
| `execDaemonWindowPssKb` | {'int': 2030} |
| `kind` | {'str': 2030} |
| `playwrightServerPssKb` | {'int': 2030} |
| `playwrightWorkerPssKb` | {'int': 2030} |
| `sandHostPssKb` | {'int': 2030} |
| `sessionSyncPssKb` | {'int': 2030} |
| `supervisorPssKb` | {'int': 2030} |
| `uaGovernorPssKb` | {'int': 2030} |
| `unrecognizedNodeProcesses` | {'int': 2030} |
| `unrecognizedNodePssKb` | {'int': 2030} |
| `webBotAuthPssKb` | {'int': 2030} |
| `windowRouterPssKb` | {'int': 2030} |
| `xfcePanelPssKb` | {'int': 2030} |
| `xvfbPssKb` | {'int': 2030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 506} |
| `kind` | {'str': 506} |
| `source` | {'str': 506} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
