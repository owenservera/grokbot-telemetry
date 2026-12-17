# sandbox_telemetry_parse — 2026-12-17 10:58:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4661550 lines=10129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4545 |
| `process_role_sample` | 4545 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4545} |
| `chromeGpuPssKb` | {'int': 4545} |
| `chromeOtherPssKb` | {'int': 4545} |
| `chromeProcesses` | {'int': 4545} |
| `chromeProfiles` | {'int': 4545} |
| `chromeRendererMaxPssKb` | {'int': 4545} |
| `chromeRendererPssKb` | {'int': 4545} |
| `chromeRenderers` | {'int': 4545} |
| `chromeTabs` | {'int': 4545} |
| `chromeTabsProbedProfiles` | {'int': 4545} |
| `chromeUtilityPssKb` | {'int': 4545} |
| `desktopPssKb` | {'int': 4545} |
| `hostPssKb` | {'int': 4545} |
| `kind` | {'str': 4545} |
| `memAvailableKb` | {'int': 4545} |
| `memTotalKb` | {'int': 4545} |
| `otherPssKb` | {'int': 4545} |
| `processes` | {'int': 4545} |
| `pssFallbackProcesses` | {'int': 4545} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4545} |
| `boundedLogPssKb` | {'int': 4545} |
| `boxNodeOtherPssKb` | {'int': 4545} |
| `cookiePersistPssKb` | {'int': 4545} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4545} |
| `execDaemonWindowProcesses` | {'int': 4545} |
| `execDaemonWindowPssKb` | {'int': 4545} |
| `kind` | {'str': 4545} |
| `playwrightServerPssKb` | {'int': 4545} |
| `playwrightWorkerPssKb` | {'int': 4545} |
| `sandHostPssKb` | {'int': 4545} |
| `sessionSyncPssKb` | {'int': 4545} |
| `supervisorPssKb` | {'int': 4545} |
| `uaGovernorPssKb` | {'int': 4545} |
| `unrecognizedNodeProcesses` | {'int': 4545} |
| `unrecognizedNodePssKb` | {'int': 4545} |
| `webBotAuthPssKb` | {'int': 4545} |
| `windowRouterPssKb` | {'int': 4545} |
| `xfcePanelPssKb` | {'int': 4545} |
| `xvfbPssKb` | {'int': 4545} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4545 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
