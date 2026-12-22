# sandbox_telemetry_parse — 2026-12-22 01:31:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7107942 lines=15412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6936 |
| `process_role_sample` | 6936 |
| `store_fuse_start` | 1528 |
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
| `chromeBrowserPssKb` | {'int': 6936} |
| `chromeGpuPssKb` | {'int': 6936} |
| `chromeOtherPssKb` | {'int': 6936} |
| `chromeProcesses` | {'int': 6936} |
| `chromeProfiles` | {'int': 6936} |
| `chromeRendererMaxPssKb` | {'int': 6936} |
| `chromeRendererPssKb` | {'int': 6936} |
| `chromeRenderers` | {'int': 6936} |
| `chromeTabs` | {'int': 6936} |
| `chromeTabsProbedProfiles` | {'int': 6936} |
| `chromeUtilityPssKb` | {'int': 6936} |
| `desktopPssKb` | {'int': 6936} |
| `hostPssKb` | {'int': 6936} |
| `kind` | {'str': 6936} |
| `memAvailableKb` | {'int': 6936} |
| `memTotalKb` | {'int': 6936} |
| `otherPssKb` | {'int': 6936} |
| `processes` | {'int': 6936} |
| `pssFallbackProcesses` | {'int': 6936} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6936} |
| `boundedLogPssKb` | {'int': 6936} |
| `boxNodeOtherPssKb` | {'int': 6936} |
| `cookiePersistPssKb` | {'int': 6936} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6936} |
| `execDaemonWindowProcesses` | {'int': 6936} |
| `execDaemonWindowPssKb` | {'int': 6936} |
| `kind` | {'str': 6936} |
| `playwrightServerPssKb` | {'int': 6936} |
| `playwrightWorkerPssKb` | {'int': 6936} |
| `sandHostPssKb` | {'int': 6936} |
| `sessionSyncPssKb` | {'int': 6936} |
| `supervisorPssKb` | {'int': 6936} |
| `uaGovernorPssKb` | {'int': 6936} |
| `unrecognizedNodeProcesses` | {'int': 6936} |
| `unrecognizedNodePssKb` | {'int': 6936} |
| `webBotAuthPssKb` | {'int': 6936} |
| `windowRouterPssKb` | {'int': 6936} |
| `xfcePanelPssKb` | {'int': 6936} |
| `xvfbPssKb` | {'int': 6936} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1528} |
| `kind` | {'str': 1528} |
| `source` | {'str': 1528} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6936 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
