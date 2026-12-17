# sandbox_telemetry_parse — 2026-12-17 17:35:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4971420 lines=10793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4847 |
| `process_role_sample` | 4847 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 4847} |
| `chromeGpuPssKb` | {'int': 4847} |
| `chromeOtherPssKb` | {'int': 4847} |
| `chromeProcesses` | {'int': 4847} |
| `chromeProfiles` | {'int': 4847} |
| `chromeRendererMaxPssKb` | {'int': 4847} |
| `chromeRendererPssKb` | {'int': 4847} |
| `chromeRenderers` | {'int': 4847} |
| `chromeTabs` | {'int': 4847} |
| `chromeTabsProbedProfiles` | {'int': 4847} |
| `chromeUtilityPssKb` | {'int': 4847} |
| `desktopPssKb` | {'int': 4847} |
| `hostPssKb` | {'int': 4847} |
| `kind` | {'str': 4847} |
| `memAvailableKb` | {'int': 4847} |
| `memTotalKb` | {'int': 4847} |
| `otherPssKb` | {'int': 4847} |
| `processes` | {'int': 4847} |
| `pssFallbackProcesses` | {'int': 4847} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4847} |
| `boundedLogPssKb` | {'int': 4847} |
| `boxNodeOtherPssKb` | {'int': 4847} |
| `cookiePersistPssKb` | {'int': 4847} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4847} |
| `execDaemonWindowProcesses` | {'int': 4847} |
| `execDaemonWindowPssKb` | {'int': 4847} |
| `kind` | {'str': 4847} |
| `playwrightServerPssKb` | {'int': 4847} |
| `playwrightWorkerPssKb` | {'int': 4847} |
| `sandHostPssKb` | {'int': 4847} |
| `sessionSyncPssKb` | {'int': 4847} |
| `supervisorPssKb` | {'int': 4847} |
| `uaGovernorPssKb` | {'int': 4847} |
| `unrecognizedNodeProcesses` | {'int': 4847} |
| `unrecognizedNodePssKb` | {'int': 4847} |
| `webBotAuthPssKb` | {'int': 4847} |
| `windowRouterPssKb` | {'int': 4847} |
| `xfcePanelPssKb` | {'int': 4847} |
| `xvfbPssKb` | {'int': 4847} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4847 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
