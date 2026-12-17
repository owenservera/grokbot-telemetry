# sandbox_telemetry_parse — 2026-12-17 10:26:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4639941 lines=10082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4524 |
| `process_role_sample` | 4524 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4524} |
| `chromeGpuPssKb` | {'int': 4524} |
| `chromeOtherPssKb` | {'int': 4524} |
| `chromeProcesses` | {'int': 4524} |
| `chromeProfiles` | {'int': 4524} |
| `chromeRendererMaxPssKb` | {'int': 4524} |
| `chromeRendererPssKb` | {'int': 4524} |
| `chromeRenderers` | {'int': 4524} |
| `chromeTabs` | {'int': 4524} |
| `chromeTabsProbedProfiles` | {'int': 4524} |
| `chromeUtilityPssKb` | {'int': 4524} |
| `desktopPssKb` | {'int': 4524} |
| `hostPssKb` | {'int': 4524} |
| `kind` | {'str': 4524} |
| `memAvailableKb` | {'int': 4524} |
| `memTotalKb` | {'int': 4524} |
| `otherPssKb` | {'int': 4524} |
| `processes` | {'int': 4524} |
| `pssFallbackProcesses` | {'int': 4524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4524} |
| `boundedLogPssKb` | {'int': 4524} |
| `boxNodeOtherPssKb` | {'int': 4524} |
| `cookiePersistPssKb` | {'int': 4524} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4524} |
| `execDaemonWindowProcesses` | {'int': 4524} |
| `execDaemonWindowPssKb` | {'int': 4524} |
| `kind` | {'str': 4524} |
| `playwrightServerPssKb` | {'int': 4524} |
| `playwrightWorkerPssKb` | {'int': 4524} |
| `sandHostPssKb` | {'int': 4524} |
| `sessionSyncPssKb` | {'int': 4524} |
| `supervisorPssKb` | {'int': 4524} |
| `uaGovernorPssKb` | {'int': 4524} |
| `unrecognizedNodeProcesses` | {'int': 4524} |
| `unrecognizedNodePssKb` | {'int': 4524} |
| `webBotAuthPssKb` | {'int': 4524} |
| `windowRouterPssKb` | {'int': 4524} |
| `xfcePanelPssKb` | {'int': 4524} |
| `xvfbPssKb` | {'int': 4524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
