# sandbox_telemetry_parse — 2026-12-16 02:50:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3209249 lines=7026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3129 |
| `process_role_sample` | 3129 |
| `store_fuse_start` | 758 |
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
| `chromeBrowserPssKb` | {'int': 3129} |
| `chromeGpuPssKb` | {'int': 3129} |
| `chromeOtherPssKb` | {'int': 3129} |
| `chromeProcesses` | {'int': 3129} |
| `chromeProfiles` | {'int': 3129} |
| `chromeRendererMaxPssKb` | {'int': 3129} |
| `chromeRendererPssKb` | {'int': 3129} |
| `chromeRenderers` | {'int': 3129} |
| `chromeTabs` | {'int': 3129} |
| `chromeTabsProbedProfiles` | {'int': 3129} |
| `chromeUtilityPssKb` | {'int': 3129} |
| `desktopPssKb` | {'int': 3129} |
| `hostPssKb` | {'int': 3129} |
| `kind` | {'str': 3129} |
| `memAvailableKb` | {'int': 3129} |
| `memTotalKb` | {'int': 3129} |
| `otherPssKb` | {'int': 3129} |
| `processes` | {'int': 3129} |
| `pssFallbackProcesses` | {'int': 3129} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3129} |
| `boundedLogPssKb` | {'int': 3129} |
| `boxNodeOtherPssKb` | {'int': 3129} |
| `cookiePersistPssKb` | {'int': 3129} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3129} |
| `execDaemonWindowProcesses` | {'int': 3129} |
| `execDaemonWindowPssKb` | {'int': 3129} |
| `kind` | {'str': 3129} |
| `playwrightServerPssKb` | {'int': 3129} |
| `playwrightWorkerPssKb` | {'int': 3129} |
| `sandHostPssKb` | {'int': 3129} |
| `sessionSyncPssKb` | {'int': 3129} |
| `supervisorPssKb` | {'int': 3129} |
| `uaGovernorPssKb` | {'int': 3129} |
| `unrecognizedNodeProcesses` | {'int': 3129} |
| `unrecognizedNodePssKb` | {'int': 3129} |
| `webBotAuthPssKb` | {'int': 3129} |
| `windowRouterPssKb` | {'int': 3129} |
| `xfcePanelPssKb` | {'int': 3129} |
| `xvfbPssKb` | {'int': 3129} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 758} |
| `kind` | {'str': 758} |
| `source` | {'str': 758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3129 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
