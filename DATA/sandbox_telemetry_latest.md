# sandbox_telemetry_parse — 2026-12-17 06:16:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4445271 lines=9668
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4334 |
| `process_role_sample` | 4334 |
| `store_fuse_start` | 990 |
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
| `chromeBrowserPssKb` | {'int': 4334} |
| `chromeGpuPssKb` | {'int': 4334} |
| `chromeOtherPssKb` | {'int': 4334} |
| `chromeProcesses` | {'int': 4334} |
| `chromeProfiles` | {'int': 4334} |
| `chromeRendererMaxPssKb` | {'int': 4334} |
| `chromeRendererPssKb` | {'int': 4334} |
| `chromeRenderers` | {'int': 4334} |
| `chromeTabs` | {'int': 4334} |
| `chromeTabsProbedProfiles` | {'int': 4334} |
| `chromeUtilityPssKb` | {'int': 4334} |
| `desktopPssKb` | {'int': 4334} |
| `hostPssKb` | {'int': 4334} |
| `kind` | {'str': 4334} |
| `memAvailableKb` | {'int': 4334} |
| `memTotalKb` | {'int': 4334} |
| `otherPssKb` | {'int': 4334} |
| `processes` | {'int': 4334} |
| `pssFallbackProcesses` | {'int': 4334} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4334} |
| `boundedLogPssKb` | {'int': 4334} |
| `boxNodeOtherPssKb` | {'int': 4334} |
| `cookiePersistPssKb` | {'int': 4334} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4334} |
| `execDaemonWindowProcesses` | {'int': 4334} |
| `execDaemonWindowPssKb` | {'int': 4334} |
| `kind` | {'str': 4334} |
| `playwrightServerPssKb` | {'int': 4334} |
| `playwrightWorkerPssKb` | {'int': 4334} |
| `sandHostPssKb` | {'int': 4334} |
| `sessionSyncPssKb` | {'int': 4334} |
| `supervisorPssKb` | {'int': 4334} |
| `uaGovernorPssKb` | {'int': 4334} |
| `unrecognizedNodeProcesses` | {'int': 4334} |
| `unrecognizedNodePssKb` | {'int': 4334} |
| `webBotAuthPssKb` | {'int': 4334} |
| `windowRouterPssKb` | {'int': 4334} |
| `xfcePanelPssKb` | {'int': 4334} |
| `xvfbPssKb` | {'int': 4334} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 990} |
| `kind` | {'str': 990} |
| `source` | {'str': 990} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4334 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
