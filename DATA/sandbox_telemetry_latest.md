# sandbox_telemetry_parse — 2026-12-16 02:12:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3182501 lines=6968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3103 |
| `process_role_sample` | 3103 |
| `store_fuse_start` | 752 |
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
| `chromeBrowserPssKb` | {'int': 3103} |
| `chromeGpuPssKb` | {'int': 3103} |
| `chromeOtherPssKb` | {'int': 3103} |
| `chromeProcesses` | {'int': 3103} |
| `chromeProfiles` | {'int': 3103} |
| `chromeRendererMaxPssKb` | {'int': 3103} |
| `chromeRendererPssKb` | {'int': 3103} |
| `chromeRenderers` | {'int': 3103} |
| `chromeTabs` | {'int': 3103} |
| `chromeTabsProbedProfiles` | {'int': 3103} |
| `chromeUtilityPssKb` | {'int': 3103} |
| `desktopPssKb` | {'int': 3103} |
| `hostPssKb` | {'int': 3103} |
| `kind` | {'str': 3103} |
| `memAvailableKb` | {'int': 3103} |
| `memTotalKb` | {'int': 3103} |
| `otherPssKb` | {'int': 3103} |
| `processes` | {'int': 3103} |
| `pssFallbackProcesses` | {'int': 3103} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3103} |
| `boundedLogPssKb` | {'int': 3103} |
| `boxNodeOtherPssKb` | {'int': 3103} |
| `cookiePersistPssKb` | {'int': 3103} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3103} |
| `execDaemonWindowProcesses` | {'int': 3103} |
| `execDaemonWindowPssKb` | {'int': 3103} |
| `kind` | {'str': 3103} |
| `playwrightServerPssKb` | {'int': 3103} |
| `playwrightWorkerPssKb` | {'int': 3103} |
| `sandHostPssKb` | {'int': 3103} |
| `sessionSyncPssKb` | {'int': 3103} |
| `supervisorPssKb` | {'int': 3103} |
| `uaGovernorPssKb` | {'int': 3103} |
| `unrecognizedNodeProcesses` | {'int': 3103} |
| `unrecognizedNodePssKb` | {'int': 3103} |
| `webBotAuthPssKb` | {'int': 3103} |
| `windowRouterPssKb` | {'int': 3103} |
| `xfcePanelPssKb` | {'int': 3103} |
| `xvfbPssKb` | {'int': 3103} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 752} |
| `kind` | {'str': 752} |
| `source` | {'str': 752} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3103 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
