# sandbox_telemetry_parse — 2026-12-17 14:07:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4815294 lines=10457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4695 |
| `process_role_sample` | 4695 |
| `store_fuse_start` | 1057 |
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
| `chromeBrowserPssKb` | {'int': 4695} |
| `chromeGpuPssKb` | {'int': 4695} |
| `chromeOtherPssKb` | {'int': 4695} |
| `chromeProcesses` | {'int': 4695} |
| `chromeProfiles` | {'int': 4695} |
| `chromeRendererMaxPssKb` | {'int': 4695} |
| `chromeRendererPssKb` | {'int': 4695} |
| `chromeRenderers` | {'int': 4695} |
| `chromeTabs` | {'int': 4695} |
| `chromeTabsProbedProfiles` | {'int': 4695} |
| `chromeUtilityPssKb` | {'int': 4695} |
| `desktopPssKb` | {'int': 4695} |
| `hostPssKb` | {'int': 4695} |
| `kind` | {'str': 4695} |
| `memAvailableKb` | {'int': 4695} |
| `memTotalKb` | {'int': 4695} |
| `otherPssKb` | {'int': 4695} |
| `processes` | {'int': 4695} |
| `pssFallbackProcesses` | {'int': 4695} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4695} |
| `boundedLogPssKb` | {'int': 4695} |
| `boxNodeOtherPssKb` | {'int': 4695} |
| `cookiePersistPssKb` | {'int': 4695} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4695} |
| `execDaemonWindowProcesses` | {'int': 4695} |
| `execDaemonWindowPssKb` | {'int': 4695} |
| `kind` | {'str': 4695} |
| `playwrightServerPssKb` | {'int': 4695} |
| `playwrightWorkerPssKb` | {'int': 4695} |
| `sandHostPssKb` | {'int': 4695} |
| `sessionSyncPssKb` | {'int': 4695} |
| `supervisorPssKb` | {'int': 4695} |
| `uaGovernorPssKb` | {'int': 4695} |
| `unrecognizedNodeProcesses` | {'int': 4695} |
| `unrecognizedNodePssKb` | {'int': 4695} |
| `webBotAuthPssKb` | {'int': 4695} |
| `windowRouterPssKb` | {'int': 4695} |
| `xfcePanelPssKb` | {'int': 4695} |
| `xvfbPssKb` | {'int': 4695} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1057} |
| `kind` | {'str': 1057} |
| `source` | {'str': 1057} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4695 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
