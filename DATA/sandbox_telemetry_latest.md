# sandbox_telemetry_parse — 2026-12-16 12:15:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3611864 lines=7892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3521 |
| `process_role_sample` | 3521 |
| `store_fuse_start` | 840 |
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
| `chromeBrowserPssKb` | {'int': 3521} |
| `chromeGpuPssKb` | {'int': 3521} |
| `chromeOtherPssKb` | {'int': 3521} |
| `chromeProcesses` | {'int': 3521} |
| `chromeProfiles` | {'int': 3521} |
| `chromeRendererMaxPssKb` | {'int': 3521} |
| `chromeRendererPssKb` | {'int': 3521} |
| `chromeRenderers` | {'int': 3521} |
| `chromeTabs` | {'int': 3521} |
| `chromeTabsProbedProfiles` | {'int': 3521} |
| `chromeUtilityPssKb` | {'int': 3521} |
| `desktopPssKb` | {'int': 3521} |
| `hostPssKb` | {'int': 3521} |
| `kind` | {'str': 3521} |
| `memAvailableKb` | {'int': 3521} |
| `memTotalKb` | {'int': 3521} |
| `otherPssKb` | {'int': 3521} |
| `processes` | {'int': 3521} |
| `pssFallbackProcesses` | {'int': 3521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3521} |
| `boundedLogPssKb` | {'int': 3521} |
| `boxNodeOtherPssKb` | {'int': 3521} |
| `cookiePersistPssKb` | {'int': 3521} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3521} |
| `execDaemonWindowProcesses` | {'int': 3521} |
| `execDaemonWindowPssKb` | {'int': 3521} |
| `kind` | {'str': 3521} |
| `playwrightServerPssKb` | {'int': 3521} |
| `playwrightWorkerPssKb` | {'int': 3521} |
| `sandHostPssKb` | {'int': 3521} |
| `sessionSyncPssKb` | {'int': 3521} |
| `supervisorPssKb` | {'int': 3521} |
| `uaGovernorPssKb` | {'int': 3521} |
| `unrecognizedNodeProcesses` | {'int': 3521} |
| `unrecognizedNodePssKb` | {'int': 3521} |
| `webBotAuthPssKb` | {'int': 3521} |
| `windowRouterPssKb` | {'int': 3521} |
| `xfcePanelPssKb` | {'int': 3521} |
| `xvfbPssKb` | {'int': 3521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 840} |
| `kind` | {'str': 840} |
| `source` | {'str': 840} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
